```json
{
  "OCRProvider": [
    {
      "Provider": "Azure",
      "Endpoint": "...",
      "Key": "..."
    }
  ],
  "LoggerType": "Console",
  "ImageFolder": ".\\images\\",
  "ScreenShotFolder": ".\\screenshot\\",
  "OCRFailFolder": ".\\OCRFail\\"
}
```
**OCRProvider** is an array which contains OCR provider information such as name, web api endpoint and access key. In existing implementation, Project2020 only contains the implementation of Azure RecognizeText api. When you add other OCR implementation, you can append your new implementation in OCRProvider array. The order of element in the array is the order of calling from Project2020 Engine component.

**Provider** is the name of the OCR provider. This name is what we use to identify the OCR service. Do not make two or more OCR providers with the same value.

**Endpoint** is the url of OCR provider. For example, Azure RecognizeText url is https://westus.api.cognitive.microsoft.com/vision/v2.0/recognizeText?mode=Printed 

**Key** is the value for authentication when interacting with OCR provider. You can have the plain text value here or set it up in system environment variable. If you set it up in system environment variable, please use %variablename% format, where variablename is the name of environment variable of key.

**LoggerType** indicates where you want to log your message during engine execution. Currently, Project2020 only supports "Console" which means that messages can only be displayed on the screen. You can extend this logger type to another type you need by extending the existing code. Current code structure is ready to be extended easily.

**ImageFolder** is the folder path that contains the image files for image searches which are defined in test e2e json.

**ScreenShotFolder** is the folder path which is used to save the screenshots that were taken in each test step in a test e2e json.

**OCRFailFolder** is the folder path which is used to save the json content returned from OCR provider when engine cannot find the target string in the json content.
