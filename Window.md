# ウィンドウ
## 作り方

ウィンドウは`windowBegin()`と`windowEnd()`で作ることができます。

`windowBegin()`と`windowEnd()`の間にコントロールを追加することで、ウィンドウ内にコントロールが配置されます。

## デフォルトウィンドウ

デフォルトウィンドウは常に最背面にある透明なウィンドウです。

ウィンドウを指定せずにコントロールを追加すると、自動的にデフォルトウィンドウにコントロールが配置されます。

## サンプル
### ソース
```cpp
#include <Siv3D.hpp>
#include "SasaGUI.hpp"

void Main()
{
    Scene::SetBackground(Palette::White);
    SasaGUI::GUIManager gui;
    while(System::Update())
    {
        gui.frameBegin();
        
        //デフォルトウィンドウに配置
        gui.label(U"Hoge");
        
        //"window"というタイトルのウィンドウを作成
        gui.windowBegin(U"window");
        //ウィンドウ内に配置
        gui.label(U"Hoge");
        gui.windowEnd();
        
        gui.frameEnd();
    }
}
```
### 実行結果
![](https://user-images.githubusercontent.com/45668272/83267258-e7be6080-a1fe-11ea-98cc-941b15eb5bb9.png)
