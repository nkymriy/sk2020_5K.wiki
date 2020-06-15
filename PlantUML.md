PlantUMLとは？  
->コードでUMLを書けるヤツ。コードで書くので変更がやりやすい。  
インストールはここから[(Google拡張機能)](https://gsuite.google.com/marketplace/app/plantuml_gizmo/950520042571?pann=cwsdp&hl=ja)
## 記法
以下を参考にした  
[クラス図の書き方](https://plantuml.com/ja/class-diagram)  

### クラス図
こんな感じでコードを書くような感覚で記述できる。
```
class User{
  boolean valid_email?(String:email)
  boolean valid_password?(String:password)
  boolean send_mail?(String:email)
}

```