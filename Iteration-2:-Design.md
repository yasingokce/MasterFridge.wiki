# Team info
## Members
* Yasin Gökçe ŞAHİN
* Eyüp Can TURGUT

## Vision Statement:

The purpose of our project is to facilitate the process of selecting food for housewives and singles at home. Imagine a system that tells you what you can do according to the materials in your closet; For example, if you have eggplant, pepper, onion, garlic, tomato and tomato paste, your fridge will offer you to cook şakşuka. The user chooses what kind of meal to prepare and the program presents recipes according to the ingredients in the fridge.

We claim that users will be satisfied with their food recommendations and the choices they make.

## Domain Analysis:

Our app will relate to users who are willing to make cooking at home and cannot decide what they want to cook. User types can be housewives, single men and ladies.
Within the application, there will be made dishes, scores and challenges. A chef will see their meals, each cook's scores, and challenges sent to cooks.
Our application is designed to automatically detect ingredients and recipes and to see how close the user is cooking to the standard. The user will have an idea about how well the food is served by comparing the food prepared by the professioneller with his / her own food.

## UML Use Case Diagram:
![Master Fridge UML Use Case Diagram](https://user-images.githubusercontent.com/48491124/54386083-430f3c00-46a9-11e9-85e6-d454c5b5169e.jpeg)

##  UML Class Diagram
![UseCase Diagram](https://user-images.githubusercontent.com/48491124/54882295-81ef7f80-4e69-11e9-9c2a-7c95c8336a08.jpeg)
##  UML Sequence Diagram
![UI Sketch](https://user-images.githubusercontent.com/48491124/54883207-7b1a3a00-4e74-11e9-8828-7cd41482462a.jpeg)
## UI Sketch:
![ui_sketch](https://user-images.githubusercontent.com/48491124/54386248-95e8f380-46a9-11e9-9108-f808e4068f4a.png)
## Key Use Case:
### To get a recipe
* User logs in
* Meal selected
* Food options are displayed
### For the registration
* User logs in
* Add nutrient
* View food categories
##  First Trial on Android
![IMG-20190324-WA0002](https://user-images.githubusercontent.com/48491124/54885226-f25ac880-4e8a-11e9-9f01-214a97e87c30.jpg)
## Video
[![IMAGE ALT TEXT HERE](https://i.ytimg.com/vi/AqB8-jijGww/hqdefault.jpg)](https://www.youtube.com/watch?v=AqB8-jijGww)
## Initial Code
> unit breakfast;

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

> end.

## Architecture:
We propose Android/iOS and desktop applications. Therefore, our IDE will be primarily Delphi, and can deploy testing applications via Windows development routine. We will use Mail helper, a free library  processing in Delphi. Additionally, we predict to use Microsoft SQL Database.