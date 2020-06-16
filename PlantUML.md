PlantUMLとは？  
->コードでUMLを書けるヤツ。コードで書くので変更がやりやすい。  
インストールはここから[(Google拡張機能)](https://gsuite.google.com/marketplace/app/plantuml_gizmo/950520042571?pann=cwsdp&hl=ja)
## 記法
以下を参考にした  
[クラス図の書き方](https://plantuml.com/ja/class-diagram)  

また、コードブロックで最初に`@startuml`を、最後に`@enduml`を指定してplantUMLの記法で書くと図を表示してくれる拡張機能があるのでそれを用いる前提でドキュメントを作ると楽かもしれない。([リンク](https://chrome.google.com/webstore/detail/pegmatite/jegkfbnfbfnohncpcfcimepibmhlkldo/related))

### クラス図
こんな感じでコードを書くような感覚で記述できる。  
↓通常のコードブロック
```
class User{
  boolean valid_email?(String:email)
  boolean valid_password?(String:password)
  boolean send_mail?(String:email)
}
```

↓`@startuml`と`@enduml`を記述したコードブロック（先述の拡張機能を入れている場合は画像で表示される）
```
@startuml
class User{
  boolean valid_email?(String:email)
  boolean valid_password?(String:password)
  boolean send_mail?(String:email)
}
@enduml
```