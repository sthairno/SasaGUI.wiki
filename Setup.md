# セットアップ

1. `SasaGUI.hpp`をプロジェクトに追加する

   (Visual Studioの場合)プロジェクトを右クリック→追加→既存の項目→`SasaGUI.hpp`を選択

2. Main.cppに以下のようにソースを書き足す

   ```diff
   #include <Siv3D.hpp>
   + #include "path/to/SasaGUI.hpp"
   
   void Main()
   {
   +   SasaGUI::SasaGUIManager gui;
       
       while(System::Update())
       {
   +       gui.frameBegin();
           
           //ここにGUIの処理を書く
           
   +       gui.frameEnd();
       }
   }
   ```