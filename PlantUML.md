PlantUMLとは？  
->コードでUMLを書けるヤツ。コードで書くので変更がやりやすい。  
インストールはここから[(Google拡張機能)](https://gsuite.google.com/marketplace/app/plantuml_gizmo/950520042571?pann=cwsdp&hl=ja)
## 記法
以下を参考にした  
[クラス図の書き方](https://plantuml.com/ja/class-diagram)  

また、コードブロックでumlを指定してplantUMLを書くと図を表示してくれる拡張機能があるのでそれを用いる前提でドキュメントを作ると楽かもしれない。([リンク](https://chrome.google.com/webstore/detail/pegmatite/jegkfbnfbfnohncpcfcimepibmhlkldo/related))

### クラス図
こんな感じでコードを書くような感覚で記述できる。
↓通常のコードブロック
```
@startuml
class User{
  boolean valid_email?(String:email)
  boolean valid_password?(String:password)
  boolean send_mail?(String:email)
}
@enduml
```

↓umlを指定したコードブロック
```uml
@startuml
class User{
  boolean valid_email?(String:email)
  boolean valid_password?(String:password)
  boolean send_mail?(String:email)
}
@enduml
```