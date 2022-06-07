Example:

`const bedrock = require('bedrock-protocol')
const client = bedrock.createClient({
  host: 'localhost',   // optional
  port: 19132,         // optional, default 19132
  username: 'kronton',   // the username you want to join as, optional if online mode
  offline: true       // optional, default false. if true, do not login with Xbox Live. You will not be asked to sign-in if set to true.
})

client.session = {
  deviceOS: /* 1-14 */
}

})`

`{
  "0": "Undefined",
  "1": "Android",
  "2": "IOS",
  "3": "OSX",
  "4": "FireOS",
  "5": "GearVR",
  "6": "Hololens",
  "7": "Win10",
  "8": "Win32",
  "9": "Dedicated",
  "10": "TVOS",
  "11": "Orbis",
  "12": "NintendoSwitch",
  "13": "Xbox",
  "14": "WindowsPhone"
}`