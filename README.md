<h1><p align="center">Hotoe <img src="assets/logo/pwt.png" alt="logo" height="30"> <br>
The main repo of every Hotoe Engine. </p>
<p align="center">
    <img src="assets/shield.png" alt="header-logo" height="20">
    <img src="https://img.shields.io/static/v1?label=&message=Wayland&color=darkgreen&">
    <img src="https://img.shields.io/static/v1?label=&message=macOS&color=yellow&">
    <img src="https://img.shields.io/static/v1?label=&message=Windows&color=orange&">
</p>
</h1><br>

## Core concept
Hotoe is a way of quick DE building with HTML, JS and CSS. Its main focus is to make customizing your PC feel as easy as making a website layout without needing to learn niche languages as QML

Instead of replacing web interfaces Hotoe gives you tools on how to make it less demanding and more reliable. It is a compilation of dozens of design decisions that you would need to write yourself if weren’t using a hotoe (electron/tauri for example)

<br><br>

## Available platforms:
- [Linux (Wayland Session)](https://github.com/KartofellFirst/Hotoe-Wayland) &nbsp;&nbsp;&nbsp;&nbsp; $${\color{darkgreen}stable}$$
- [MacOS](https://github.com/KartofellFirst/Hotoe-MacOS) &nbsp;&nbsp;&nbsp;&nbsp; $${\color{yellow}planned}$$
- [Windows](https://github.com/FaultedSapiens/Hotoe-Windows) &nbsp;&nbsp;&nbsp;&nbsp; $${\color{red}alpha\ \ \(paused\)}$$
  
<br><br>

## Quick start 
*Requirements:*  
- Hotoe [<— how to install?](Installation.md)
- Basic HTML skills (optional)
<br><br>

**ONE minute separates you from your Hello World app** 
---
*Take your HTML frontend from whatever web app you have or use this default VSCode template below*

<details><summary>I don’t understand</summary>
It's fine, follow step by step: <br>
0. Make sure <a href="Installation.md">hotoe CLI</a> is installed and working on your device 
1. Create a folder for your project somewhere, to keep files organized <br>
2. Create a file named <code>index.html</code> in this folder <br>
3. Right-click it and open with your text editor (not browser) <br>
4. Paste the text from the template below into it and follow further steps
</details>

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>Hello World!</h1>
</body>
</html>
```
---
*Add `SIR` at the end of the `<body>` tag. And `CLOSE()` somewhere:*<br>
<sup>CLOSE() to close the application. SIR - Set as Input Region. Minimal requirements for every application: at least one way to close it + area to interact with it</sup>
```html
<body SIR> <!-- this should do -->
    <h1 onclick="CLOSE()">Hello World!</h1>
</body>
```
---
*Save and run this in your project's folder:*
```
hotoe run
```
**Done!**  
If you have figured out how to close it (click the "Hello World!" text if don't), I think we can finish this quickstart right here. <br>
For further instructions check [API docs](Fluent-X.md) or give it to your agent to study. <br>
You can also see our [projects gallery](Showcase.md) <br>

**Welcome to the community!~**

<br><br>

## Contributing
Open issues (slow) or contact directly to the repository owner (fast). 

Everyone who helps with the project get added to [NOTICE](NOTICE)

<br><br>

## License
This project is licensed under the [MIT License](LICENSE)

<br><br>

$${\color{gray}\sim\ With\ love\ from\ Hotoe\ Team\ \sim}$$

