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

## WPFセマフォ
```cs
    /// <summary>
    /// App.xaml の相互作用ロジック
    /// </summary>
    public partial class App : Application
    {
        private string semaphoName = System.IO.Path.GetFileNameWithoutExtension(@System.Reflection.Assembly.GetExecutingAssembly().Location);
        private System.Threading.Semaphore semaphore;
        private bool IsNewInstance;

        protected override void OnStartup (StartupEventArgs e)
        {
            try
            {
                semaphore = new System.Threading.Semaphore(1, 1, semaphoName, out IsNewInstance);
                if (!IsNewInstance)
                {
                    MessageBox.Show("既に起動しています。");
                    this.Shutdown();
                    return;
                }
                semaphore.WaitOne();
            }
            catch
            {
                if (IsNewInstance)
                {
                    this.semaphore.Release();
                    this.semaphore.Dispose();
                }
            }
        }

        protected override void OnExit (ExitEventArgs e)
        {
            base.OnExit(e);
            if (IsNewInstance)
            {
                this.semaphore.Release();
            }
            this.semaphore.Dispose();
        }
    }
```

