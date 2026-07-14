O que ele faz

Ele cria os seguintes valores na chave:

HKEY_CURRENT_USER\Software\Microsoft\Office\16.0\Outlook\PST

MaxLargeFileSize = 204800 (200 GB)
WarnLargeFileSize = 199680 (195 GB)

Como aplicar

Feche o Outlook.

Dê um duplo clique no arquivo Outlook_200GB_OST_PST.reg.

Confirme a importação para o Registro do Windows.

Reinicie o Outlook.

Observação importante

Apesar de essa configuração permitir arquivos muito maiores, um OST de 200 GB é extremamente grande. Se o seu OST já estiver próximo desse tamanho ou apresentar erros, aumentar o limite pode não resolver o problema caso o arquivo esteja corrompido.

Nesse cenário, como sua conta é IMAP, a melhor solução costuma ser:

Fechar o Outlook.
Renomear ou excluir o arquivo .ost.
Abrir o Outlook novamente para que ele recrie o OST e sincronize os e-mails do servidor.
