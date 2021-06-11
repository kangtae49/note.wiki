## vscode
- VSCodeUserSetup-x64-1.56.2.exe
### extentions
- python
- ESLint
- Prettier - Code formatter
- Material Theme
- Material Icon Theme


## git download
- Git-2.32.0-64-bit.exe

## chocholatey
### powershell(admin) 에서 설치 후 close
### powershell(admin)
```
choco install adobereader
choco install python
choco install microsoft-windows-terminal
```
## terminal 바탕화면 드래그

### ubuntu (store)

## wsl2
- https://docs.microsoft.com/ko-kr/windows/wsl/install-win10
```
wsl --set-version Ubuntu-xx.xx 2
```

## terminal settings.json default 변경

## oh my zsh (ubuntu 에서 설치)
### zsh
```
sudo apt install zsh
```
### oh my zsh
### settings.json
```
    "profiles": 
    {
        "defaults": {
            "colorScheme": "VSCode",
            "fontFace": "MesloLGS NF"
        },
```
### terminal splash - Monokai Night

### powerlevel10k
- font 설치 
- ~/.zshrc 설정
'''
ZSH_THEME="powerlevel10k/powerlevel10k"
LS_COLORS="ow=01;36;40" && export LS_COLORS
'''
- vscode font-family  MesloLGS NF 추가

### 
```
Rainbow
Unicode
24-hour format
Angled
Sharp
Flat
One Line
Compact
Many icons
Concise
No
3
y
```
## vscode setting
- shell Windows settings.json
```
{
    "workbench.iconTheme": "material-icon-theme",
    "editor.fontFamily": "MesloLGS NF,Consolas, 'Courier New', monospace",
    "terminal.integrated.automationShell.windows": "C:\\Windows\\System32\\wsl.exe"
}
```
## resetting
```
p10k configure
```