# Commands by language

Safira understands five languages at the same time. Changing the interface language **does not change** what the language accepts: every command always works, even mixed on the same line.

```python
age receives 18
if age is greater than 17 { mostre "Maior de idade" }
repeat 2 vezes { show "Hi" }
```

Output:

```text
Maior de idade
Hi
Hi
```

## The same program in each language

### 🇺🇸 English

```python
name = "Ana"
if name is equal to "Ana" then {
    show "Hello, " + name
} else {
    show "Who are you?"
}
```

Output:

```text
Hello, Ana
```

### 🇧🇷 Português

```python
nome = "Ana"
se nome for igual a "Ana" então {
    mostre "Olá, " + nome
} senão {
    mostre "Quem é você?"
}
```

Output:

```text
Olá, Ana
```

### 🇪🇸 Español

```python
nombre = "Ana"
si nombre es igual a "Ana" entonces {
    muestra "Hola, " + nombre
} si no {
    muestra "¿Quién eres?"
}
```

Output:

```text
Hola, Ana
```

### 🇨🇳 简体中文

```python
名字 = "Ana"
如果 名字 等于 "Ana" 那么 {
    显示 "你好, " + 名字
} 否则 {
    显示 "你是谁?"
}
```

Output:

```text
你好, Ana
```

### 🇯🇵 日本語

```python
名前 = "Ana"
もし 名前 等しい "Ana" なら {
    表示 "こんにちは, " + 名前
} そうでなければ {
    表示 "だれですか?"
}
```

Output:

```text
こんにちは, Ana
```

> [!NOTE]
> In Chinese and Japanese, **separate words with spaces**, because nothing segments those languages automatically. A number can touch its unit, as in `1秒`. In Japanese the command comes before its values, as in `もし n 大なり 5 なら`, because the grammar has a single order.

## Command table

The table shows the main form of each command. Most commands accept other phrases too.

### Show and ask

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `show` | `mostre` | `muestra` | `显示` | `表示` |
| `show on this line` | `mostre nessa linha` | `mostrar en esta linea` | `同行显示` | `続けて表示` |
| `in color` | `na cor` | `en color` | `颜色` | `色` |
| `inserting` | `inserindo` | `insertando` | `填入` | `埋め込み` |
| `receives` | `recebe` | `recibe` | `设为` | `は` |
| `what the user types` | `o que o usuário digitar` | `lo que escribe el usuario` | `输入` | `入力` |
| `save the answer in` | `guarde a resposta em` | `guarda la respuesta en` | `保存回答到` | `回答を保存` |
| `the number that the user enters` | `o número que o usuário digitar` | `el número que ingresa el usuario` | `输入数字` | `数字入力` |

### Conditions

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `if` | `se` | `si` | `如果` | `もし` |
| `then` | `então` | `entonces` | `那么` | `なら` |
| `else` | `senão` | `si no` | `否则` | `そうでなければ` |
| `else if` | `senão se` | `si no si` | `否则如果` | `そうでなくもし` |
| `is equal to` | `for igual a` | `es igual a` | `等于` | `等しい` |
| `is different from` | `for diferente de` | `es diferente de` | `不等于` | `等しくない` |
| `is greater than` | `for maior que` | `es mayor que` | `大于` | `大なり` |
| `is less than` | `for menor que` | `es menor que` | `小于` | `小なり` |
| `is greater than or equal to` | `for maior ou igual a` | `es mayor o igual a` | `大于等于` | `以上` |
| `is less than or equal a` | `for menor ou igual a` | `es menor o igual que` | `小于等于` | `以下` |
| `and` | `e` | `y` | `并且` | `かつ` |
| `or` | `ou` | `o` | `或者` | `または` |
| `true` | `verdadeiro` | `verdad` | `真` | `真` |
| `false` | `falso` | `falso` | `假` | `偽` |

### Math and text

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `plus` | `mais` | `mas` | `加` | `足す` |
| `minus` | `menos` | `menos` | `减` | `引く` |
| `multiplied by` | `multiplicado por` | `multiplicado por` | `乘` | `掛ける` |
| `divided by` | `dividido por` | `dividido por` | `除以` | `割る` |
| `elevated by` | `elevado a` | `elevado a` | `的次方` | `乗` |
| `increase ... in` | `incremente ... em` | `incrementar ... en` | `增加 ... 给` | `増やす ... を` |
| `decrease ... in` | `decremente ... em` | `decrementar ... en` | `减少 ... 给` | `減らす ... を` |
| `a random number between ... and` | `um número aleatório entre ... e` | `un número aleatorio entre ... y` | `随机数 ... 到` | `乱数 ... から` |
| `in upper case` | `em maiúsculo` | `en mayusculas` | `转大写` | `大文字` |
| `in lower case` | `em minúsculo` | `en minusculas` | `转小写` | `小文字` |
| `in capitalized` | `captalizado` | `captalizado` | `首字母大写` | `先頭大文字` |
| `type of` | `o tipo de` | `tipo de` | `类型` | `型` |
| `replace ... with ... in the variable` | `substitua ... por ... na variável` | `reemplace ... con ... en la variable` | `替换 ... 为 ... 在变量` | `置換 ... を次に ... 変数` |

### Loops and functions

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `repeat ... times` | `repita ... vezes` | `repetir ... veces` | `重复 ... 次` | `繰り返す ... 回` |
| `repeat forever` | `repita pra sempre` | `repetir para siempre` | `永远重复` | `ずっと繰り返す` |
| `while` | `enquanto` | `mientras` | `当` | `条件ループ` |
| `for each ... from ... to` | `para cada ... de ... até` | `para cada ... desde ... hasta` | `对于 ... 从 ... 到` | `数える ... を ... から` |
| `scroll through ... assigning in` | `percorra ... atribuindo em` | `desplazar ... asignando en` | `遍历 ... 放入` | `順番に ... 取り出す` |
| `break` | `pare` | `detener` | `跳出` | `抜ける` |
| `continue` | `continue` | `continuar` | `继续` | `次へ` |
| `function` | `função` | `funcion` | `函数` | `関数` |
| `return` | `retorne` | `volver` | `返回` | `返す` |
| `import` | `importe` | `incluir` | `导入` | `読み込む` |

### Lists

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `list of` | `lista de` | `lista de` | `列表` | `リスト` |
| `in position` | `na posição` | `en posición` | `位置` | `位置` |
| `add` | `adicione` | `añadir` | `添加` | `追加` |
| `at the end of the list of` | `no final da lista de` | `al final de la lista de` | `到列表末尾` | `リスト末尾` |
| `at the start of the list of` | `no início da lista de` | `al inicio de la lista de` | `到列表开头` | `リスト先頭` |
| `remove ... from the list of` | `remova ... da lista de` | `eliminarlo ... de la lista de` | `移除 ... 从列表` | `削除 ... リストから` |
| `have ... in the list of` | `tiver ... na lista de` | `tener ... en la lista de` | `有 ... 在列表` | `含む ... リスト内` |
| `the size of the list of` | `o tamanho da lista de` | `el tamaño de la lista de` | `列表长度` | `リストの長さ` |

### Files, errors and time

| English | Português | Español | 简体中文 | 日本語 |
|---|---|---|---|---|
| `create the file` | `crie o arquivo` | `crea el archivo` | `创建文件` | `ファイル作成` |
| `delete the file` | `delete o arquivo` | `eliminar el archivo` | `删除文件` | `ファイル削除` |
| `read the file` | `leia o arquivo` | `lea el archivo` | `读取文件` | `ファイル読み込み` |
| `add ... to the file` | `adicione ... no arquivo` | `agregue ... al archivo` | `写入 ... 到文件` | `書き込む ... ファイルへ` |
| `overwrite ... to the file` | `sobrescreva ... no arquivo` | `sobrescribir ... al archivo` | `覆盖 ... 到文件` | `上書き ... ファイルへ` |
| `try` | `tente` | `tratar` | `尝试` | `試す` |
| `except` | `se der erro` | `si sale mal` | `如果出错` | `エラーなら` |
| `if it doesn't go wrong` | `senão der erro` | `si no sale mal` | `如果没出错` | `エラーなしなら` |
| `finally` | `em qualquer caso` | `finalmente` | `最后` | `最後に` |
| `wait ... seconds` | `espere ... segundos` | `esperar ... segundos` | `等待 ... 秒` | `待つ ... 秒` |
| `play ... for` | `toque ... por` | `tocar ... por` | `播放 ... 持续` | `鳴らす ... 長さ` |
| `clear` | `limpe a tela` | `limpiar la pantalla` | `清屏` | `画面消去` |
| `interrupt` | `interrompa` | `interrumpir` | `结束程序` | `プログラム終了` |
| `press` | `apertar`, `pressionar` | `presiona` | `按下` | `押した` |
| `hold` | `segurar` | `mantiene` | `按住` | `押している` |
| `release` | `soltar` | `suelta` | `松开` | `離した` |
| `on` | `ao` | `al` | `在` | `とき` |
| `do nothing` | `não faça nada` | `no hagas nada` | `什么都不做` | `何もしない` |

Inside the IDE, the full list is in **Help > Available commands**. This table comes from the dictionary used by the automated tests, which run each command in each language.
