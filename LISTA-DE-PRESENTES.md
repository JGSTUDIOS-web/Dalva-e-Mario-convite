# Lista de presentes online (um presente só pode ser escolhido uma vez)

Enquanto o campo dbUrl do index.html estiver vazio, o site funciona em modo de teste: o presente só fica indisponível no aparelho de quem o escolheu. Para valer para todos os convidados, crie um banco gratuito no Firebase:

1. Entre em console.firebase.google.com, toque em Adicionar projeto, dê um nome e crie (pode desativar o Google Analytics).
2. No menu Criação, abra Realtime Database e toque em Criar banco de dados. Escolha o local e o modo de teste.
3. Abra a aba Regras, apague tudo, cole o texto abaixo e toque em Publicar:

{
  "rules": {
    "escolhidos": {
      ".read": true,
      "$id": { ".write": "!data.exists()", ".validate": "newData.val() === true" }
    },
    "nomes": {
      "$id": { ".write": "!data.exists()" }
    }
  }
}

4. Na aba Dados, copie o endereço que aparece no topo (começa com https:// e termina em firebaseio.com ou firebasedatabase.app).
5. No index.html, no bloco "EDITE AQUI", cole esse endereço dentro das aspas de dbUrl:"" e envie o arquivo de novo ao GitHub.

Como funciona: cada presente confirmado é gravado uma única vez e some para os outros. Os nomes de quem escolheu cada presente ficam guardados só no Firebase, em nomes, e só o casal vê, na aba Dados. Se alguém escolher por engano, o casal apaga o item em escolhidos e em nomes.

Importante: o site dos convidados e o site dos padrinhos usam o mesmo banco. Cole o MESMO endereço (dbUrl) nos dois index.html, assim um presente escolhido em um site também some no outro.
