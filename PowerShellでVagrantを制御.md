いちいちvagrantコマンドを入力しなくてよくなる

事前準備
管理者権限でPowerShellを起動し下記コマンドで開放する

```
Set-ExecutionPolicy RemoteSigned
```

以降下記のように実行できる

```
.\script\vagrant_up_--provision.ps1
```