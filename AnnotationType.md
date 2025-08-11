### 処理対象

- AnnotationType_ZoneTransfer
  - オブジェクトのゾーン間移動
- AnnotationType_ModifiedLife
  - ライフの増減
- AnnotationType_NewTurnStarted
  - ターンの開始
- AnnotationType_TokenCreated
  - トークン生成
  - affectorId: トークンを生成するAbilityInstance
  - affectedIds: 生成されるトークン

### 処理対象外

- AnnotationType_RevealedCardCreated
  - カードが公開された際に発生するイベント
- AnnotationType_SyntheticEvent
  - 「～に際し」で発生するイベント？
  - 例えばペインランドセット時に2点ライフを払うとか。
