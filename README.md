# Laboratório OpenShift

Manifestos de referência para um blog e PostgreSQL. Use um projeto de laboratório separado. Revise as imagens para o registro do seu cluster antes de aplicar. A imagem do blog é uma referência local de exemplo. O volume usa a classe padrão do cluster.

Provisione fora do Git o Secret **sample-database**, com as chaves **database-user**, **database-password**, **database-name** e **database-url**. O blog recebe a URL por referência ao Secret. O banco usa as três primeiras chaves. Não insira valores reais nos manifestos.

Os arquivos são exemplos. Não há provisionamento automático nem comprovação de execução em cluster.
