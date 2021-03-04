windowsのターミナルはSSHできないので、private_networkを利用する。  
また、private_networkでホストのブラウザやIDEからアクセスできるようになる

下記をコメントインする

```
  # Create a private network, which allows host-only access to the machine
  # using a specific IP.
  config.vm.network "private_network", ip: "192.168.33.10"
```

再設定

```
vagrant reload
```

接続先ホスト名に192.168.33.10、接続先ポートに22を指定してください。  
ユーザー名、パスワードは共にvagrant。  
秘密鍵を指定。  

探し方

```
vagrant ssh-config
```



