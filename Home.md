Welcome to the Project2020 wiki!

EngineConfig.json explanation:

`
{
  "OCRProvider": [
    {
      "Provider": "Azure",
      "Endpoint": "https://westus.api.cognitive.microsoft.com/vision/v2.0/recognizeText?mode=Printed",
      "Key": "xxxxxxx"    <-- **This can be read from system environment variable**
    }
  ],
  "LoggerType": "Console",  <-- **for now, Console is the only type**
  "TestJsonFileFolder": ".\\E2EFiles\\",
  "ImageFolder": ".\\images\\",
  "ScreenShotFolder": ".\\screenshot\\",
  "OCRFailFolder": ".\\OCR-Fail\\"
}
`

***

TestE2E json sample explanation: