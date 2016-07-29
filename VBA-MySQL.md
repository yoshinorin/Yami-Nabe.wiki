#### 1.VBEの参照設定
* 「Microsoft ActiveX Data Objects」の参照を追加する。

#### 2.MySQL ODBCドライバ
* ダウンロードとインストールする。

```sql
	Dim conn As New ADODB.Connection
	conn.ConnectionString = "Driver={MySQL ODBC 5.3 Unicode Driver};" & _
							"Server=サーバ; " & _
							"Port=ポート; " & _
							"Database=接続先DB; " & _
							"User="ユーザ名;" & _
							"Password=パスワード";"

	On Error GoTo Err
		conn.Open

	Err:
		MsgBox (Err.Description)
	End Sub
```