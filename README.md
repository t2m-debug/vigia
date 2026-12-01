# vigia

Confere a cada 10 minutos se `https://nossoevento.online/api/saude` responde `"ok":true`.

- **Fora do ar** (3 tentativas seguidas, com 30 s entre elas): abre a issue "fora do ar", e o GitHub avisa por e-mail e pelo app. Enquanto continuar fora, comenta de hora em hora.
- **De volta:** fecha a issue com a hora em que voltou.

Para testar o aviso, rode o workflow à mão (Actions → vigia → Run workflow) com um endereço que não existe. Depois rode de novo com o endereço padrão, para fechar a issue.

Este repositório é público só para não gastar minutos do GitHub Actions. Ele não tem código nem dados do site.
