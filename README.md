
using System;
using System.IO;

class Program
{
    static void Main()
    {
        string path = @"C:\WatchFolder";
        Directory.CreateDirectory(path);

        FileSystemWatcher w = new FileSystemWatcher(path);

        w.Created += (s, e) => Log("Created: " + e.Name);
        w.Deleted += (s, e) => Log("Deleted: " + e.Name);
        w.Renamed += (s, e) => Log("Renamed: " + e.OldName + " to " + e.Name);

        w.EnableRaisingEvents = true;

        Console.WriteLine("Watching folder... Press Enter to stop.");
        Console.ReadLine();
    }

    static void Log(string msg)
    {
        string log = DateTime.Now + " - " + msg;
        File.AppendAllText(@"C:\WatchFolder\log.txt", log + "\n");
        Console.WriteLine(log);
    }
}

