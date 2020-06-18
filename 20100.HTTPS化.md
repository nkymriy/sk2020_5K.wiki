(メモなので多分どっかでつまります・・)

## HTTPS(HTTP over TLS)の対応
Let's Encryptを使ってHTTPS通信が出来る用に設定する。  
1.証明書の発行
```
#certbotのインストール
apt update
apt install certbot

#Let's Encryptで証明書を発行する。(/etc/letsencrypt/live/配下にdomain名のフォルダが生成される)
certbot certonly --webroot --webroot-path /var/www/html/ -d your_domain -m your_mailaddr
```
2.Apacheの設定にhttpsを使う用に設定する
```
#<VirtualHost *:443>内に追記
  SSLEngine on
  SSLProtocol all -SSLv2
  SSLCertificateKeyFile   /etc/letsencrypt/live/hoge.com/privkey.pem
  SSLCertificateChainFile /etc/letsencrypt/live/hoge.com/chain.pem
  SSLCertificateFile      /etc/letsencrypt/live/hoge.com/cert.pem
```

3.HTTPでアクセスされた場合にHTTPSに自動リダイレクトさせる
(例 *この場合hoge.comドメイン内全てでリダイレクトが発生するので複数運営している時等は不都合かもしれない)
```
<virtualhost *:80>
  Servername hoge.com
  RewriteEngine on
  RewriteCond %{HTTP_HOST} ^hoge\.com
  RewriteRule ^/(.*)$ https://hoge.com/$1 [R=301,L]
</virtualhost>
```