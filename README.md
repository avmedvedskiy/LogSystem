# LogSystem

Пакет для Unity: пишет сообщения `Debug.Log`, предупреждения и ошибки игры в текстовые файлы на устройстве и отправляет эти файлы на ваш сервер. Ещё умеет сделать и отправить скриншот.

- Запись работает сразу: нужен один компонент в первой сцене.
- Отправка сама не начинается. Проект задаёт адрес и вид запроса и сам решает, когда отправлять, например по кнопке «Написать в поддержку».

## Требования

| Что | Значение |
| --- | --- |
| Unity | 2022.2 и новее. В `package.json` указано `2018.4`, но код использует `Application.exitCancellationToken`, а он появился в 2022.2 |
| [UniTask](https://github.com/Cysharp/UniTask) | обязателен. В зависимостях пакета он не указан, поэтому ставится отдельно |
| Встроенные модули Unity | `Unity Web Request` и `Screen Capture`. В новом проекте они включены |
| Платформы | запись логов: Android, iOS, Windows, macOS, Linux и редактор. WebGL не поддерживается. Скриншоты: Android, iOS и редактор |

## Установка

Добавьте в `Packages/manifest.json`:

```json
{
  "scopedRegistries": [
    {
      "name": "npmjs",
      "url": "https://registry.npmjs.org",
      "scopes": ["com.avmedvedskiy"]
    }
  ],
  "dependencies": {
    "com.avmedvedskiy.logsystem": "1.2.1",
    "com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask"
  }
}
```

Если UniTask уже есть в проекте, вторую зависимость не добавляйте. Если ваш код лежит в своей сборке (`.asmdef`), добавьте в неё ссылки `Unity.LogSystem.Runtime` и `UniTask`. Пространство имён пакета — `LogSystem`.

## Быстрый старт

1. Откройте первую сцену игры. Она должна загружаться один раз за запуск.
2. Создайте в корне сцены отдельный объект, например `Logs`.
3. Добавьте на него компонент `LogService`.

В инспекторе одно поле:

| Поле | По умолчанию | Что значит |
| --- | --- | --- |
| `Sessions Count` | `3`, от 1 до 5 | сколько прошлых запусков хранить. Файл текущего запуска сюда не входит |

При старте компонент вызывает `DontDestroyOnLoad`, поэтому объект живёт до выхода из игры. Это работает только для объекта в корне сцены.

## Файлы

Папка — `Logs` внутри [`Application.persistentDataPath`](https://docs.unity3d.com/ScriptReference/Application-persistentDataPath.html).

| Файл | Что в нём |
| --- | --- |
| `log0.txt` | текущий запуск |
| `log1.txt` | прошлый запуск |
| `log2.txt`, `log3.txt` и дальше | более старые запуски |

**Ротация** (сдвиг старых файлов) происходит при каждом старте: `log0` становится `log1`, `log1` становится `log2`, самый старый файл удаляется. При `Sessions Count = 3` в папке до четырёх файлов. Если уменьшить это число в обновлении игры, лишние старые файлы останутся на устройстве и будут отправляться вместе с остальными.

**Размер не ограничен.** Файл растёт, пока игра пишет в лог.

**Формат.** Кодировка UTF-8. Одна запись:

```text
12.5<TAB>LogТекст сообщения
стек вызовов
```

- Первое число — секунды от запуска игры. Дробная часть отделяется точкой или запятой, это зависит от языка системы.
- Дальше тип: `Log`, `Warning`, `Error`, `Assert` или `Exception`. Между типом и текстом разделителя нет.
- Подробность стека задаётся в `Player Settings > Stack Trace`.
- Даты, версии игры, модели устройства и id игрока в файле нет. Если они нужны, выведите их через `Debug.Log` при старте или передайте вместе с запросом.

**Когда данные попадают на диск.** Записи сначала копятся в памяти и сохраняются порциями по несколько килобайт. Всё накопленное сохраняется также при уходе в фон, возврате из фона и обычном выходе.

- Необработанное исключение C# записывается как обычное сообщение типа `Exception`.
- Если процесс упал или его закрыла система, последние несколько килобайт могут пропасть. Самого падения в файле нет. После перезапуска лог этого запуска лежит в `log1.txt`.

## Отправка логов

| Тип | Кто пишет | Что делает |
| --- | --- | --- |
| `ILogRequestFactory` | проект | `CreateRequest(byte[] bytes, string fileName)` создаёт запрос для одного файла |
| `ILogSenderService`, `LogSenderService` | пакет | `SendAsync()` отправляет все файлы из папки `Logs` по очереди, один запрос на файл |
| `LogService.GetFiles()` | пакет | перебирает пути к файлам, если нужен свой способ отправки |

### Пример

Запрос к серверу:

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using LogSystem;
using UnityEngine;
using UnityEngine.Networking;

public sealed class LogRequestFactory : ILogRequestFactory
{
    private readonly string _url;

    public string UserId { get; set; }

    public LogRequestFactory(string url)
    {
        _url = url;
    }

    public UnityWebRequest CreateRequest(byte[] bytes, string fileName)
    {
        // Пустая строка в MultipartFormDataSection вызывает исключение.
        string user = string.IsNullOrEmpty(UserId) ? "unknown" : UserId;
        string time = DateTime.UtcNow.ToString("yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture);
        string type = fileName.EndsWith(".png", StringComparison.Ordinal) ? "image/png" : "text/plain";

        var form = new List<IMultipartFormSection>
        {
            new MultipartFormDataSection("user", user),
            new MultipartFormDataSection("time", time),
            new MultipartFormDataSection("build", $"{Application.platform} {Application.version}"),
            new MultipartFormFileSection("file", bytes, fileName, type)
        };

        UnityWebRequest request = UnityWebRequest.Post(_url, form);
        request.timeout = 30;
        return request;
    }
}
```

Компонент на том же объекте `Logs`:

```csharp
using System;
using Cysharp.Threading.Tasks;
using LogSystem;
using UnityEngine;

[RequireComponent(typeof(LogService))]
public sealed class LogUploader : MonoBehaviour
{
    [SerializeField] private string _url = "https://logs.example.com/upload";

    private LogService _logService;
    private LogRequestFactory _requestFactory;
    private ILogSenderService _logSender;
    private IScreenshotSenderService _screenshotSender;
    private bool _isSending;

    private void Awake()
    {
        _logService = GetComponent<LogService>();
        _requestFactory = new LogRequestFactory(_url);
        _logSender = new LogSenderService(_logService, _requestFactory);
        _screenshotSender = new ScreenshotSenderService(_requestFactory);
    }

    public void SetUserId(string userId)
    {
        _requestFactory.UserId = userId;
    }

    public async UniTask SendLogsAsync()
    {
        // В WebGL компонент LogService выключает себя сам.
        if (_isSending || !_logService.enabled)
            return;

        _isSending = true;
        try
        {
            await _logSender.SendAsync();
        }
        catch (Exception e)
        {
            Debug.LogException(e);
            // После исключения старый отправитель больше ничего не отправит.
            _logSender = new LogSenderService(_logService, _requestFactory);
        }
        finally
        {
            // Полный перебор снова открывает log0.txt, если отправка прервалась.
            foreach (string _ in _logService.GetFiles())
            {
            }

            _isSending = false;
        }
    }

    public UniTask SendScreenshotAsync()
    {
        return _screenshotSender.SaveAndSendAsync();
    }
}
```

Вызов из обработчика кнопки: `uploader.SendLogsAsync().Forget();`. Держите один `LogSenderService` на игру: если два отправителя работают одновременно, один завершится ошибкой `IOException`. По той же причине не перебирайте `GetFiles()` во время отправки.

### Что происходит при отправке

- На время отправки `log0.txt` закрыт. Сообщения, которые пришли в это время, в файл не попадут.
- Файлы после отправки не удаляются. Следующий вызов отправит их ещё раз.
- Имена `log0.txt`, `log1.txt` одинаковы у всех игроков и сдвигаются при каждом запуске. Различайте файлы на сервере по игроку и времени.
- Пустые файлы пропускаются. Посторонние файлы в папке `Logs` отправляются тоже.
- Файл целиком читается в память. Ограничьте размер запроса на сервере.
- Таймаута в пакете нет, задайте его в `CreateRequest`. Без него зависший запрос блокирует отправку.
- `SendAsync()` не сообщает результат. Успех виден только в консоли: `Send done log0.txt`.

### Ошибки и повтор

| Что случилось | Что делает `LogSenderService` | Можно ли повторить |
| --- | --- | --- |
| Нет сети, таймаут, ответ 4xx или 5xx | пишет ошибку в консоль, остальные файлы не отправляет, исключения наружу нет | да, тем же объектом. Но **запись в `log0.txt` остановлена** до следующей полной отправки или перезапуска |
| Исключение в `CreateRequest`, при чтении файла или нет папки `Logs` | исключение выходит из `SendAsync()` | нет. Все следующие вызовы этого объекта **молча ничего не делают**, запись в `log0.txt` остановлена. Нужен новый `LogSenderService` или перезапуск игры |
| Отправка уже идёт | сразу возвращается | да, после её окончания |

Пример выше обходит обе остановки.

## Скриншот

`ScreenshotSenderService.SaveAndSendAsync()` сохраняет кадр в `SupportScreen.png`, ждёт появления файла до 20 секунд, передаёт его в тот же `ILogRequestFactory` и после успешной отправки удаляет.

- В кадр попадает всё, что сейчас на экране. Вызывайте метод до открытия окна поддержки, если нужен экран игры.
- Файл лежит в `Application.persistentDataPath`, а в редакторе — в папке проекта, рядом с `Assets`.
- В сборках для Windows, macOS и Linux не работает: Unity сохраняет кадр в другую папку, и ожидание заканчивается ошибкой `TimeoutException`.
- Ожидание зависит от `Time.timeScale`. При `timeScale = 0` метод не завершится, пока время не пойдёт снова.
- Все исключения метод ловит сам и пишет в консоль. После ошибки сети вызов можно повторить. После таймаута или исключения в `CreateRequest` этот объект больше ничего не отправит, нужен новый `ScreenshotSenderService`.

## Личные данные

В файлы попадает всё, что игра и её плагины пишут через `Debug.Log` в главном потоке. Файлы не шифруются.

- Не выводите в лог токены, пароли, ключи, почту, данные платежей и ответы сервера целиком.
- Не передавайте ключи в адресе запроса: пакет пишет `request.url` в консоль, а при отправке скриншота и в `log0.txt`.
- Ключ, записанный в коде игры, можно достать из сборки. Не считайте его секретом: проверяйте и ограничивайте запросы на сервере.
- На скриншоте могут быть имя игрока и переписка.
- Отправка логов — это передача данных игрока. Укажите её в политике конфиденциальности.

## WebGL и редактор

- **WebGL.** `LogService` выключает себя при старте: файлов нет, `DontDestroyOnLoad` не вызывается. Первый `SendAsync()` заканчивается `DirectoryNotFoundException`, следующие ничего не делают. Не вызывайте отправку в WebGL. То же самое в редакторе, если выбрана платформа WebGL.
- **Редактор.** Запись идёт только в Play Mode, каждый вход в него — новый запуск со сдвигом файлов. На Windows папка обычно `%userprofile%\AppData\LocalLow\<компания>\<игра>\Logs`.

## Частые ошибки

- **В логе нет начала запуска.** Сообщения до `Awake` компонента не записываются. Держите `LogService` в самой первой сцене.
- **Нет сообщений из фоновых потоков.** Пакет подписан на `Application.logMessageReceived`, а это событие приходит только для главного потока.
- **Запись прекратилась.** Кроме ошибок отправки, её останавливает выключение компонента или объекта: повторное включение запись не возобновляет.
- **Файлы сдвигаются чаще, чем запускается игра.** Сцена с `LogService` загружается повторно и создаёт второй экземпляр. Пакет от этого не защищает. На Windows второй экземпляр завершится ошибкой `IOException`.
- **`IOException` при чтении `log0.txt`.** Файл открыт на запись. Читайте его внутри `foreach (string path in logService.GetFiles())`.
- **Запись остановилась после своего кода с `GetFiles()`.** Перебор нужно довести до конца. `break`, исключение или `First()` оставляют `log0.txt` закрытым.
- **Файлы пустые.** Проверьте, не выключены ли логи в сборке через `Debug.unityLogger.logEnabled` или `filterLogType`.
