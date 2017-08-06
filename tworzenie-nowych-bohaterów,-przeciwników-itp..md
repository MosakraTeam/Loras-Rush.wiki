## Sprity pasujące do konwencji gry znajdziesz [TU](https://www.spriters-resource.com/pc_computer/diablo2diablo2lordofdestruction/)

* Jeżeli chcesz utworzyć bohatera skopiuj folder **"heroes/hBarb"**.
* Jeżeli chcesz utworzyć przeciwnika skopiuj folder **"heroes/spikeFiend"**.

_Od teraz bohatera/przeciwnika bd nazywał spritem._

* Nazwij go (folder) tak jak chcesz nazywać sprite w skrypcie lua.

* W miejsce plików png zawierających animacje wklej własne.

* Otwórz plik **"hero.lua"**

* Poustawiaj odpowiednie wysokości i szerokości dla wszystkich **sheetOption** w pliku

Przykładowe nazewnictwo: **"h_neutral_SheetOption"** oznacz, że opcje odnoszą się do obrazka **"neutral.png"**

* We wszystkich funkcjach **"newImageSheet"** zmień folder **"hBarb"** na własny (ten w którym się znajdujesz)

* Jeżeli prędkość którejś animacji nie pasuje do bohatera można ją zmienić zmiennymi na samej górze pliku

Przykładowe nazewnictwo: zmienna **"neutralTime"** odnosi się do pliku **"neutral.png"** i sheetOption "h_neutral_SheetOption"

* W funkcji **hero** umieszczone są statystyki sprite (**h['stats']**). Można je dowolnie zmieniać