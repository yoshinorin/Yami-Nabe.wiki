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
## プロセス名で絞り込んでKill
```cs
    class Program
    {
        static void Main (string[] args)
        {
            string name = Console.ReadLine();
            var processes = System.Diagnostics.Process.GetProcesses().Where(x => x.ProcessName == name);

            foreach(var process in processes)
            {
                process.Kill();
            }
        }
    }
``` 