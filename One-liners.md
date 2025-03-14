### Lock machine
`rundll32.exe user32.dll,LockWorkStation`

### Get system boottime
```
systeminfo | findstr /I /C:"system boot"
pause
```

### Find out network port state
`netstat -ano -P tcp | .\findstr.exe /I "8080"` 

### Get Wi-Fi BSSID
`netsh wlan sh int | findstr /I bssid`

### Verify checksum (MD2 MD4 MD5 SHA1 SHA256 SHA384 SHA512)
`certutil -hashfile %path2file% md5`

### Current directory ops
_show current directory full path:_  
`echo "%~dp0"`

_find file in current directory by template and show full path:_  
`for /F %%F in ( "template*.ext" ) DO ( echo "%~dp0%%~nxF" )`

_find file in current directory by template and show only name:_  
`for /F %%F in ( "template*.ext" ) DO ( echo "%%~nxF" )`

### Recursive get all files by "modified" (set date-to)
`forfiles /p %some_directory% /s /c "cmd /c echo @path @fsize @fdate" /d +%dd.mm.yyyy%`

### Recursive copy files (selected by extension) from subfolders to 1 destination
_output cannot be the same folder_  
`for /r %root_dir_with_subdirs% %f in (*.%ext%) do @copy "%f" %output_dir%`

### Execute some command for each element
`for /F "usebackq tokens=*" %%A in ( path2list ) DO ( [command] %%A )`

### Get disk smart (adm privileges requires for remote execution)
`WMIC /Node:REMOTECOMPUTER DiskDrive GET Caption, Status`

### unix watch analogue (not a one-liner, sry)
```
@echo off
:loop
  cls
  netsh wlan sh int | findstr /I signal
  timeout /t 5 > NUL
goto loop
```