##  UML Class Diagram
![UseCase Diagram](https://user-images.githubusercontent.com/48491124/54882295-81ef7f80-4e69-11e9-9c2a-7c95c8336a08.jpeg)
##  UML Sequence Diagram
![UI Sketch](https://user-images.githubusercontent.com/48491124/54883207-7b1a3a00-4e74-11e9-8828-7cd41482462a.jpeg)
##  First Trial on Android
![IMG-20190324-WA0002](https://user-images.githubusercontent.com/48491124/54885226-f25ac880-4e8a-11e9-9f01-214a97e87c30.jpg)
## Video
[![IMAGE ALT TEXT HERE](https://i.ytimg.com/vi/AqB8-jijGww/hqdefault.jpg)](https://www.youtube.com/watch?v=AqB8-jijGww)
## Initial Code
> `unit breakfast;

> interface

> uses
>   System.SysUtils, System.Types, System.UITypes, System.Classes, System.Variants,
>   FMX.Types, FMX.Controls, FMX.Forms, FMX.Graphics, FMX.Dialogs, FMX.Objects
>   ,Androidapi.JNI.GraphicsContentViewText,
>   FMX.Helpers.Android
>   ,IdURI,
> {$IFDEF ANDROID}
>   Androidapi.Helpers,
>   Androidapi.JNI.App, Androidapi.JNI.Net, Androidapi.JNI.JavaTypes
> {$ENDIF ANDROID}

> {$IFDEF MSWINDOWS}
>   Winapi.ShellAPI, Winapi.Windows
> {$ENDIF MSWINDOWS}

> {$IFDEF IOS}
>     Macapi.Helpers, iOSapi.Foundation, FMX.Helpers.iOS
> {$ENDIF IOS};

> type
>   TForm1 = class(TForm)
>     Text1: TText;
>     procedure Text1Click(Sender: TObject);
>   private
>     { Private declarations }
>   public
>     { Public declarations }
>   end;

> var
>   Form1: TForm1;
>   Intent: JIntent;

> implementation

> {$R *.fmx}
> {$R *.LgXhdpiPh.fmx ANDROID}

> procedure TForm1.Text1Click(Sender: TObject);
> begin
>     Intent := TJIntent.Create;
>   Intent.setAction(TJIntent.JavaClass.ACTION_VIEW);
>   Intent.setData(StrToJURI('https://www.youtube.com/watch?v=OfNWWckIcXs'));
>   SharedActivity.startActivity(Intent);
> end;

> end.`