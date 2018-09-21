Para o jogo LUP a folha de estilo a ser seguida foi inspirada na do <a href = "https://google.github.io/styleguide/cppguide.html">google</a>

#### Identação:
 * A identação do código deve seguir o padrão de tab de 4 espaços;
 * A chave de abertura do bloco deve estar na mesma linha que a declaração do mesmo com um espaço de distancia;

 ```
 if(other.Is(PLAYER))    // Errado!
 {
     distanceLeft = 0;
 }

 if(other.Is(PLAYER)) {  // Correto!
     distanceLeft = 0;
 }

 ```

 * Todo bloco, mesmo se possuir apenas uma linha, deve ter chaves;
 * As linhas devem conter até 80 caracteres;
 * Após uma quebra de linha dentro da declaração, deve-se continuar na linha de baixo com a identação seguindo o inicio da declaração.
 ```
 sprite.Render(box.getX() + Camera::pos.getX(), box.getY() + Camera::pos.getY(),
               correctedAngle);
 ```
 * Os operadores aritméticos devem conter um espaço antes e após serem inseridos.
```
         a+b=c     // Errado!
         a + b = c // Correto!
```
 * Em casos de quebra de linha, sinais de operações devem estar no final da linha anterior.

 ```
         box.setX(planet->box.getCenterX() + ((planet->box.getW()/2 +
                  planet->box.getCenterY() + alturaInicial)* cos(arc)));
 ```
#### Nomes de variáveis e funções:
Todos os nomes devem ser auto-explicativos (ou o mais significativo possível) e em inglês.
  - <b>variáveis:</b> o nome deve começar com letra minuscula, ser feito em camelCase;

`maxDistance`
  - <b>constantes:</b> o nome deve estar todo em maiúsculo com underline para separar as palavras;

`PI`
  - <b>métodos:</b> o nome dos métodos deve começar com letra maiúscula seguindo o padrão de camelCase;

`IsDead()`

  - <b>classes:</b> o nome deve começar com letra maiúscula seguindo o camelCase;

`EnemyJellyfish`

- <b>arquivos:</b> o nome deve ser o mesmo da classe;  

`EnemyJellyfish.cpp`
#### Comentários:
Os comentários devem ser feitos em inglês utilizado /**/ em casos de múltiplas linhas e // em linhas únicas.
  - <b>variáveis:</b> o nome da variável deve ser comentado quando tiver uma função importante ou complexa no código, não sendo dispensado a utilização de um bom nome na declaração do mesmo;
  - <b>variáveis globais:</b> deve ter um comentário com a explicação do porque a variável é global;
  - <b>métodos:</b> dever ser feito, antes de cada função, um comentário descrevendo o que a função faz e como usá-la, caso seja muito obvio, o comentário pode ser dispensado.
  - <b>classes:</b> deve ser feito um comentário explicando o propósito da classe no arquivo .h, sendo dispensavel caso seja autoexplicativo pelo nome.
  - <b>implementação:</b> deve ser feito um comentário caso algo no código da função seja muito complexo;

#### Headers:
Todos os arquivos deve conter um header com o nome do arquivo e seu propósito, como o exemplo abaixo:

        /*********************************************************
           * File: Energy.h
           * Purpose: "Energy" class declaration
        *********************************************************/

#### Inicialização:
As variaveis devem ser declaradas e inicializadas o mais perto possivel de seu uso com um valor inicial e um comentário explicando o valor inicial utilizado.
```
float rotation = angle;
arc = rotation * PI / HALF_TURN;
```
#### If e Else:
* Não deve ter espaços dentro do parentesis que indica a condição;
* O Else deve estar na mesma linha que o fechamento de chaves do if;
* Deve haver um espaço entre o if ou else e a abertura de parentesis e um espaço entre o fechamento de parentesis e a abertura de chaves, assim como deve haver um espaço entre o fechamento de chaves e o else;

        if (chunk) {
		   Mix_HaltMusic();
		   Mix_FadeOutMusic(0);
		   Mix_FreeChunk(music);
        } else {
		   Mix_FadeOutMusic(0);
        }

#### Ponteiros:
* Não deve haver espaço entre a variavel do ponteiro e o '.' ou a '->';
* O '*' ou o '&' devem vir junto da variavel, sem espaço;
```
somaRotation = planet->somaRotation;
```
