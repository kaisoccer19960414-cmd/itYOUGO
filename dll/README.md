

https://github.com/user-attachments/assets/79631e60-d5e1-4738-96dd-3e27ec8f8f03

# DLL (Dynamic Link Library)

> 一言で言うと: **プログラムが動くときに、必要な部品を、あとから借りてくる仕組みです。**

## 動画(約1分半)

<!-- ここに dll-explainer.mp4 を、編集画面へドラッグ&ドロップして貼る -->

音声: VOICEVOX:春日部つむぎ

## 英語の正式名称とニュアンス

| 単語 | 意味 |
|---|---|
| Dynamic | 動的。実行するときに(あらかじめ決めない) |
| Link | 結びつける |
| Library | 部品の集まり(図書館ではなく、関数の置き場) |

## 全体像(Windowsの中で、どこにあるか)

Windows自身が、DLLの層でできています。アプリは、まず `kernel32.dll` や `user32.dll` を呼びます。

![Windowsの層](img/dll_layers.png)

- `kernel32.dll` : ファイル・メモリ・プロセスなどの基本の部品
- `user32.dll` : ウィンドウ・メッセージなどの部品
- `kernelbase.dll` / `ntdll.dll` : その下の層。`kernel32.dll` の多くの関数は、`ntdll.dll` の関数を包んだものです
- カーネル(`ntoskrnl.exe`) : ここから先は、DLLではなくOS本体です

※ `user32.dll` からカーネルまでの経路は、この図では省略しています。

## なぜ必要になったか(問題 → 解決)

1. **問題**: 部品を、アプリ1本ごとにコピーして入れると(静的リンク)、アプリが100本なら部品も100個になります。部品が2MBなら、200MBです(たとえ話の数字です)。部品にバグが見つかったら、100本全部を作り直します。
2. **そこで**: 部品を1つのファイルにして、みんなで借りることにしました。これがDLLです。100本でも2MBです。バグ修正も、DLL1つの差し替えで済みます。
3. **新しい問題**: そのファイルを書き換えると、借りている全アプリに影響します。これが **DLL Hell** と呼ばれる問題です。

![静的リンクと動的リンク](img/dll_static_vs_dynamic.png)

歴史: DLLはWindowsの初期から使われていて、Windows 1.0〜3.11では、GUIの土台がDLLでした。OS/2 1.0も、OS/2のAPI全体をDLLで提供していました。

## 自分のPCで試す(cmd)

**① kernel32.dll を使っているプロセスを、全部出す**

```
tasklist /m kernel32.dll
```

筆者の環境では、114プロセスが出ました。全員が、同じ1つのDLLを借りています。数はPCごとに違います。

**② 1つのプロセスが借りているDLLを、全部出す**

```
tasklist /m /fi "imagename eq explorer.exe"
```

**③ PythonからDLLの関数を直接呼ぶ(メッセージボックスが出ます)**

```
python -c "import ctypes; ctypes.windll.user32.MessageBoxW(0,'hello','DLL',0)"
```

**④ kernel32.dll に、自分のプロセスIDを聞く**

```
python -c "import ctypes; print(ctypes.windll.kernel32.GetCurrentProcessId())"
```

**⑤ 存在しないDLLを借りようとする(見つからないエラーになります)**

```
python -c "import ctypes; ctypes.WinDLL('nothing.dll')"
```

## 試験での出方

- 静的リンク(部品をコピーして入れる)と、動的リンク(実行時に借りる)の違い
- 共有ライブラリ: WindowsではDLL、Linuxでは `.so`

## 出典

- [Dynamic-link library (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic-link_library)
- [DLL Hell (Wikipedia)](https://en.wikipedia.org/wiki/DLL_Hell)
- [The Old New Thing: How were DLL functions exported in 16-bit Windows?](https://devblogs.microsoft.com/oldnewthing/20060714-16/?p=30513)
- [OS/2 Museum: OS/2 1.0](https://www.os2museum.com/wp/?p=313)
- [Microsoft Learn: tasklist](https://learn.microsoft.com/windows-server/administration/windows-commands/tasklist)
- [Wikibooks: Windows System Architecture](https://en.wikibooks.org/wiki/Windows_Programming/Windows_System_Architecture)
- [NirSoft: Windows 7 Kernel Architecture Changes (kernelbase.dll)](https://www.nirsoft.net/articles/windows_7_kernel_architecture_changes.html)
