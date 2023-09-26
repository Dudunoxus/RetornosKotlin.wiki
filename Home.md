* Começamos com o basico, criando a base do programa e testamos com "ola mundo".

      fun olaMundo(){
      println("ola Mundo")
      }

* É importante que voce deixe bem separado, as funçoes dos retonos. entao, de varios espaços e ja de uma utilidade ao item que foi deixado como apenas uma funçao, dando mais resultados para ela. esse Ola mundo sera exibido varias vezes, entao vamos eixar ela bem afastada.

      fun main(){
      olaMundo
      olaMundo
      olaMundo
       }

* Dessa forma, sera exibido varios "Ola mundo" sem a necessidade de sempre mostras println varias vezes separadamente. Agora, vamos dar Bem vindo para o usuario que esta utilizando o programa.É facil, destacamos a funçao e a nomeamos, colocamos tambem a mensagem destinada para ser utilizada no retorno. No meu caso, irei utilizar o nome "bemV".

       fun bemV(nome: String) {
       println("bem vindo" + nome)
       }

* O nome que sera somado estara na parte de retornos, entao desça a tela para dar uma funcionalidade para ela, antes que voce se esqueça! E é algo bem simples de ser feito, coloque o nome da variavel e em seguida de um nome.


      bemV("Dudu")


* voltamos para cima, para fazer mais uma funçao. uma que ira juntar o nome dado anteriormente, iremos dar uma idade, voce deve criar a funçao idade e dar String ao nome de antes, para que seja possivel a soma, logo depois apresentamos ao usuario com println, dessa forma.

      fun idade(nome:String,idade:Int){
      println(nome + " tem "+idade+" anos")
      }

* Fique atento as letras maiusculas e as aspas, elas costumam passar despercebidas. Agora, voltamos la embaixo nos retornos, e damos uma idade ao que foi destacado agora. tao Simples quanto ao anterior.

      idade("Dudu",18)

* Otimo, agora vamos testar uma soma para ver que tudo esta funcionando corretamente. começamos com a funçao e eu recomendo deixar algo simples como "soma", sempre deixando a funçao como inteiro para que seja possivel a soma.

       fun soma(n1:Int,n2:Int){
       println(n1+n2)
       }
  
* agora, descem,os novamente para os retornbamos e mostramos os numeros a serem somados e entrarem na soma.

       soma(2,2)
       soma(5,7)

* para finalizar, vamos dar um complemento a essa soma, que tambem vai precisar de um retorno para ser exibido e funcionar, dessa vez vamos utilizar as () de forma diferente.

        fun incremento(x: Int): Int) {
        return ( x + 1 )
        }

* descemos novamente ate os retonos e la adiocionamos o valor que sera adicionadao a soma

        var resultado=incremento(40)
        println(resultado)
      
