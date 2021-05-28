Итак, попробуем проверить саму идею. Для этого нам надо как минимум успешно запустить простейший UI тест для вебстайта. Традиционно "потестируем" форму поиска в гугле. 

Примеров как подключить этот элемент управления есть целая куча, но нас интересует как именно мы можем поднять этот элемент в проекте с тестами. Для этого важно знать и помнить две вещи:

WebView2 для корректной работы требует “нормально” запущенной формы (т.е. должен крутиться стандартный message pump)

WebView2 взаимодействует с chroumum через OLE, причем в STA модели. 

Это значит нам нужно “прикинуться” обычным WinForms приложением. (И да, не обязательно WinForms, это мог быть WPF с тем же успехом). 

Единственное условие для начала - надо установить WebView2. Как это сделать описано на сайте Микрософт.

Теперь создаем net50-windows проект и включаем в нем WinForms. 

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net50-windows</TargetFramework>
    <UseWindowsForms>true</UseWindowsForms>
  </PropertyGroup>
</Project>
```

Добавляем к нему пакеты с nuget Microsoft.Web.WebView2, System.Text.Json для работы с WebView. А поскольку будем пробовать сделать тесты - добавляем еще и Microsoft.NET.Test.Sdk, xunit, xunit.runner.visualstudio и FluentAssertions.

Создаем обычную формочку с именем WebBrowserForm которую бросаем элемент управления WebView2. Делаем WebView2 объект видимым снаружи. Объявляем заодно парочку свойств. Одно будет флагом что инициализация элемента управления завершилась, а другое о том что идет навигация. 

```C#
partial class WebBrowserForm 
{
    ...
    public WebView2 WebView => webViewControl;
    public bool LoadingCompled { get; private set; } = false;
    public bool NavigationCompleted { get; private set; } = false;
```

После инициализации формы добавляем принудительную инициализацию WebView2

```C#
partial class WebBrowserForm 
{
    ...
    public WebBrowserForm()
    {
        InitializeComponent();
        webViewControl.EnsureCoreWebView2Async();
    }
```

Подписываемся на события InitializationCompleted, NavigationStarting и NavigationCompleted и расставляем нужные флаги

```C#
partial class WebBrowserForm 
{
    ...
    private void webViewControl_CoreWebView2InitializationCompleted(object sender, 
        CoreWebView2InitializationCompletedEventArgs e)
        => LoadingCompled = true;
    
    private void webViewControl_NavigationCompleted(object sender, 
        CoreWebView2NavigationCompletedEventArgs e)
        => NavigationCompleted = true;
 
    private void webViewControl_NavigationStarting(object sender, 
        CoreWebView2NavigationStartingEventArgs e)
        => NavigationCompleted = false;
```

Добавим еще методы для навигации

```C#
partial class WebBrowserForm 
{
    ...
    public void NavigateTo(string url)
    {
        NavigationCompleted = false;
        webViewControl.CoreWebView2.Navigate(url);
    }
  
    public void SetContent(string html)
    {
        NavigationCompleted = false;
        webViewControl.CoreWebView2.NavigateToString(html);
    }
```

Форма готова. Теперь нам надо прикинуться WinForms приложением. Для этого потребуется отдельный поток. 

Создаем класс драйвера, запускаем в нем поток и в уже потоке поднимаем форму. Обратите внимание что поток обязательно должен быть STA. 

```C#
public sealed class WebBrowserDriver : IDisposable
{
    private WebBrowserForm mForm = null;
    private Thread mThread = null;
    
    public void Start()
    {
         if (mThread == null || !mThread.IsAlive)
         {
            mThread = new Thread(Runner);
            mThread.IsBackground = true;
            mThread.SetApartmentState(ApartmentState.STA);
            mThread.Start();
        }
    }

    public void Dispose()
    {
        mForm.Dispose();
        mForm = null;
    }

   	private void Runner()
    {
        Application.EnableVisualStyles();
        Application.SetCompatibleTextRenderingDefault(false);
        Application.Run(mForm = new WebBrowserForm());
    }
}
```
WinForms требует обращения к форме и элементам управления из того же потока, в котором форма создана. Для этого надо обязательно обращаться к ним через Invoke. Для этого у нас будет специальный метод Perform в двух версиях - для Action и для Func<T>.

```C#
public sealed class WebBrowserDriver : IDisposable
{
  private void Perform(Action action)
  {
    if (mForm != null)
    {
      if (mForm.InvokeRequired)
         mForm.Invoke(action);
      else
         action();
      return;
    }
    throw new InvalidOperationException("The form is not initialized");
}
private T Perform<T>(Func<T> function)
{
  if (mForm != null)
  {
     if (mForm.InvokeRequired)
        return (T)mForm.Invoke(function);
     else
        return function();
  }
  throw new InvalidOperationException("The form is not initialized");
}
```

Теперь добавим операции с формой, и заодно начнем её закрывать при Dispose. 

```C#
public sealed class WebBrowserDriver : IDisposable
{
  public void Close() => Perform(() => mForm.Close());
  public bool HasCore
  {
    get => Perform(() => mForm.WebView.CoreWebView2 != null);
  }

public bool NavigationCompleted
  {
    get => Perform(() => mForm.NavigationCompleted);
  }

  public void Navigate(string url)
  {
    Perform(() => mForm.NavigateTo(url));
    while (!mForm.NavigationCompleted)
      Thread.Yield();
  }

  public void SetContent(string content)
  {
      Perform(() => mForm.SetContent(content));
      while (!mForm.NavigationCompleted)
        Thread.Yield();
  }

  public void Show(bool show) => Perform(() => mForm.Visible = show);

  public void Start(int timeout = 1000)
  {
    if (mThread == null || !mThread.IsAlive)
    {
      mThread = new Thread(Runner);
      mThread.IsBackground = true;
      mThread.SetApartmentState(ApartmentState.STA);
      mThread.Start();
      DateTime end = DateTime.Now.AddMilliseconds(timeout);
      while (mForm == null || !mForm.Visible || !mForm.LoadingCompled)
      {
        Thread.Yield();
        if (DateTime.Now >= end)
          throw new TimeoutException();
      }
    }
  }

  public void Dispose()
  {
    if (mThread.IsAlive)
      Close();
    mForm.Dispose();
    mForm = null;
  }
```

Проверим добавив простенький тест - работает ли оно. Создаем класс Test.

```C#
public class Test
{
	[Fact]
  public void Do()
  {
  	using var f = new WebBrowserDriver();
    f.Start();
    f.HasCore.Should().BeTrue();
    f.Show(true);
    f.Navigate("https://www.google.com");
  }
}
```

Запускаем тест из Visual Studio Test Explorer - все ок - окошко мелькает, а если поставить точку останова - то можно увидеть что поисковая форма гугль действительно загружается. 

Т.е. технически вставить WebView2 в тест можно. Но достаточно ли этого для замены Selenium? Пока нет, нам надо как минимум уметь читать и устанавливать значения аттрибутов, а так же инициировать действия.

Прямого доступа к DOM WebView2 нам не дает, но позволяет исполнять JavaScript и возвращать если надо результат в виде Json дерева. Отлично, добавим в наш драйвер методы для вызова скриптов. 

```C#
public sealed class WebBrowserDriver : IDisposable
{
  public string ExecuteScriptRaw(string script)
  {
     var task = Perform(() => mForm.WebView.ExecuteScriptAsync(script));
     task.Wait();
     while (!mForm.NavigationCompleted)
       Task.Yield();
     if (task.Exception != null)
	throw task.Exception;
    return task.Result;
  }
  
  public T ExecuteScript<T>(string script)
  {
     string s = ExecuteScriptRaw(script);
     if (s == null || s == "null")
       return default(T);
     return JsonConvert.DeserializeObject<T>(s);
  }
}
```

Теперь не будем дальше засорять класс драйвера, начнем лепить к нему extensions с нужными нам функциями. В первую очередь попробуем прикрутить XPath. 

```C#
public static class WebBrowserDriverExtensions
{
    public static string EvaluateXPathString(this WebBrowserDriver driver, 
                                           string xpath) 
      => driver.ExecuteScript<string>($"document.evaluate(\"{xpath}\", document, null, XPathResult.STRING_TYPE).stringValue");

    public static double EvaluateXPathNumber(this WebBrowserDriver driver, 
                                           string xpath) 
      => driver.ExecuteScript<double>($"document.evaluate(\"{xpath}\", document, null, XPathResult.NUMBER_TYPE).numberValue");
    
    public static bool EvaluateXPathBool(this WebBrowserDriver driver, 
                                       string xpath) 
    => driver.ExecuteScript<bool>($"document.evaluate(\"{xpath}\", document, null, XPathResult.BOOLEAN_TYPE).booleanValue");

```

Проверим, добавив в наш тест проверки содержимого браузера через XPath выражения

```C#
public class Test
{
  [Fact]
  public void Do()
  {
    …
    //check that button exists
    f.EvaluateXPathBool("count(/html/body//input[@name='btnK']) > 0").Should().BeTrue();
    //check button name attribute
    f.EvaluateXPathString("/html/body//input[@name='btnK']/@name").Should().Be("btnK");
    f.EvaluateXPathNumber("count(/html/body//input[@name='btnK'])").Should().BeGreaterThan(0);
  }
}
```

Работает! Теперь экспроприируем идею By методов у Selenium и сделаем свой класс Element с локаторами по name, id и xpath

```C#
public sealed class Element
{
  public enum LocatorTypes
  {
    Name,
    Id,
    XPath,
  }
  public LocatorTypes LocatorType { get; }
  public string Locator { get; }
  public int? Index { get; }

  private Element(LocatorTypes locatorType, string locator, int? index = null)
  {
    LocatorType = locatorType;
    Locator = locator;
    Index = index;
  }

  public static Element ByName(string name, int index = 0) => new Element(LocatorTypes.Name, name, index);

  public static Element ById(string id) => new Element(LocatorTypes.Id, id);

  public static Element ByXPath(string expression) => new Element(LocatorTypes.XPath, expression);

  internal string CreateAccessor()
  {
    return LocatorType switch
    {
      LocatorTypes.Id => $"document.getElementById('{Locator}')",
      LocatorTypes.Name => $"document.getElementsByName('{Locator}')[{Index}]",
      LocatorTypes.XPath => $"document.evaluate(\"{Locator}\", document, null, XPathResult.FIRST_ORDERED_NODE_TYPE)",
      _ => throw new InvalidOperationException($"Unsupported locator type {LocatorType}")
    };
  }

  internal string CheckIfExists()
  {
    return LocatorType switch
    {
      LocatorTypes.Id => $"document.getElementById('{Locator}') != null",
      LocatorTypes.Name => $"document.getElementsByName('{Locator}').length > 0",
      LocatorTypes.XPath => $"document.evaluate(\"count({Locator})>0\", document, null, XPathResult.BOOLEAN_TYPE).booleanValue",
      _ => throw new InvalidOperationException($"Unsupported locator type {LocatorType}")
    };
  }
}
```

И добавим методы для проверки наличия, установки значения и нажатия кнопки в класс с расширениями в класс WebBrowserDriverExtensions.  

```C#
public static class WebBrowserDriverExtensions
{
  public static bool Exists(this WebBrowserDriver driver, Element locator) 
    => driver.ExecuteScript<bool>(locator.CheckIfExists());

  public static void SetValue(this WebBrowserDriver driver, 
                              Element locator, string value) 
    => driver.ExecuteScriptRaw($"{locator.CreateAccessor()}.value = '{value}'");

  public static void Click(this WebBrowserDriver driver, Element locator) 
    => driver.ExecuteScriptRaw($"{locator.CreateAccessor()}.click()");
```

Попробуем сделать сценарий… Хотя нет, там же надо будет ждать пока мы перейдем по нажатию кнопки на результаты поиска. Добавим еще парочку методов - для чтения текущего URL и метод для ожидания с таймаутом. 

```C#
public static class WebBrowserDriverExtensions
{
  public static string Location(this WebBrowserDriver driver) 
     => driver.ExecuteScript<string>("document.location.href");

  public static void WaitFor(this WebBrowserDriver driver, 
                             Func<WebBrowserDriver, bool> signal, 
                             double? timeoutInSeconds = null)
  {
    DateTime start = DateTime.Now;
    TimeSpan? waitTime = timeoutInSeconds != null ? 
    TimeSpan.FromSeconds((double)timeoutInSeconds) : null;
	
    while (!signal(driver))
    {
       Thread.Sleep(1);
       if (waitTime != null && (DateTime.Now - start) > waitTime.Value)
          throw new TimeoutException();
    }
  }
```

Вот теперь можно закончить сценарий - заполняем форму поиска, нажимаем кнопку, ждем результатов и проверяем что в выдаче искомые результаты есть на первой же странице. 

```C#
public class Test
{
   [Fact]
   public void Do()
   {
     using var f = new WebBrowserDriver();
     f.Start();
     f.Navigate("https://www.google.com");
     f.SetValue(Element.ByName("q"), "gehtsoft");
     f.Click(Element.ByName("btnK"));
     f.WaitFor(d => d.Location().StartsWith("https://www.google.com/search"), 1);
     f.EvaluateXPathBool("count(/html/body//cite[text()='https://gehtsoftusa.com']) > 0").Should().BeTrue();
}
```

Результат: 

Сценарий работает, не требует никаких лишних телодвижений для создания, исполняется за 1.5 секунды (против до 10-15 секунд через Selenium) и устойчив (тоже в отличии от Selenium) к таким действиям как “пользоваться мышкой” или вообще “переключиться с окна браузера в другое место”. Это обещается до 10 раз ускорение тестов, что уже само по себе не плохо. И да, позже, с помощью custom assertions во fluent можно будет сделать его еще более читаемым. 

Для меня это значит что усилия в то, чтобы создать альтернативное решение для Selenium вполне могут оправдаться, особенно если удасться сдружить с WebApplicationFactory для ASP.NET приложений и запускать вообще всё в рамках одного процесса - и сервер, и браузер и сами тесты. Но это уже тем для дальнейший экспериментов. Если тема окажется интересной для уважаемой публики обязательно опишу что получилось.

Если кто захочется поиграться или следить за дальнейшей судьбой эксперимента - добро пожаловать в репозиторий с примером. Буду надеяться что идея найдет поддержку и в мире, и внутри компании, так что в итоге превратиться в интересный open source проект. 

Всем спасибо за внимание, надеюсь было интересно и полезно. 