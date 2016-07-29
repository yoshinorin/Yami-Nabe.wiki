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