## ファイル作成
```cs
if(File.Exists(path))
{
  File.Delete
}

  using (var fs = File.Create(path))
  {
    if(fs != null)
    {
      fs.Close();
    }
}
```
## Private リフレクション
```cs
public void A<T>(T a)
{
  var x = a.GetType().GetFields(System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Instance);
  var y = a.GetType().GetProperties(System.Reflection.BindingFlags.NonPublic | System.Reflection.BindingFlags.Instance);
}
```