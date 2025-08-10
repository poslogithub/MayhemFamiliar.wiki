###  「JsonParser: JSON文字列のパース中に例外が発生」というエラーがログに出力される
- After parsing a value an unexpected character was encountered: A. Path '**DeckSummariesV2**[10].**Name**', line 1, position 177462.
- After parsing a value an unexpected character was encountered: A. Path 'Courses[12].**CourseDeckSummary.Name**', line 1, position 22814.

続けて上記のようなエラーメッセージが出力されている場合は、所持しているデッキの名前に特定の文字列が含まれていることが原因です。<br />
害は無いので無視してください。<br />

### Windows Speech APIってもっと話者いたと思うんだけど？
下位互換性を保つ目的で、新しい話者が使えなくなっています。<br />
それと、日本語話者しか使えません。<br />

### Can I use MayhemFamiliar in English?
Not Supported.<br />

### VOICEVOXはrun.exeでもいいの？ 必ずしもエディターを起動する必要は無い？ エンジンだけ起動していれば良い？
はい。

### VOICEVOXを起動しているのに話者一覧が表示されない
http://localhost:50021/ にアクセスして、VOICEVOX Engineページが表示されるか確認してください。<br />
表示されない場合、考えられる原因として以下が挙げられます。<br />
- VOICEVOXが起動していない
- VOICEVOXのバージョンが古い
- VOICEVOX Engineの待ち受けポート番号が異なっている
- 何らかの原因で50021番ポートにアクセスできない
- etc...