## Installation

Go to https://ui.vision/#get and select the UI.Vision RPA for Chrome and download and run.

Create a folder called C:\UIVIsion

`{`
  `"Name": "RunSpiceworksNetMon",`
  `"CreationDate": "2019-11-28",`
  `"Commands": [`
    `{`
      `"Command": "XRun",`
      `"Target": "C:\\Program Files (x86)\\Google\\Chrome\\Application\\chrome.exe",`
      `"Value": ""`
    `},`
    `{`
      `"Command": "open",`
      `"Target": "http://localhost:8080/login",`
      `"Value": ""`
    `},`
    `{`
      `"Command": "type",`
      `"Target": "id=user_email",`
      `"Value": "support@xxx.com.au"`
    `},`
    `{`
      `"Command": "type",`
      `"Target": "id=user_password",`
      `"Value": "xxxxxxxx"`
    `},`
    `{`
      `"Command": "click",`
      `"Target": "xpath=//*[@id=\"login_form\"]/div/div[3]/button",`
      `"Value": ""`
    `}`
  `]`
`}`



## Error #204: It seems Kantu is not installed yet - or you need to turn on *Allow access to file URLs* for Kantu in your browser extension settings.

To solve this, enable *Allow access to file URLs* in Chrome > Settings > Extensions > UI.Vision Kantu for Chrome > Details > Allow access to file URLs option

## Task Scheduler

Resources: 

https://forum.ui.vision/t/run-a-macro-hourly/175/2



