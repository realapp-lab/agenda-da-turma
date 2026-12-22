# Agenda da Turma — caderno de estudos musicais

Aplicativo web instalável para professora e alunas, com caderno individual, acompanhamento de estudos e sincronização pelo Firebase.

## O que está incluído

- Cadastro e login de professora e alunas.
- Notas, cronograma semanal, anotações, pagamentos e jornada de estudos.
- Mensalidade definida no cadastro da aluna; no calendário, marque os meses pagos e anexe comprovantes em PDF ou imagem (até 8 MB).
- Backup e importação de cadastros antigos.
- Nova aba **Métodos MSA** com áreas para MSA e volumes 1, 2, 3 e 4.
- App instalável (PWA), ícones, manifesto e cache atualizado.

## Abrir os PDFs na aba Métodos

Na aba **Métodos MSA**, escolha no aparelho o PDF correspondente a cada método. O documento abre no visualizador da própria página e também pode ser aberto em uma nova guia. A seleção fica apenas na memória desta página: não é enviada ao Firebase e precisa ser refeita depois de atualizar ou fechar a página.

Os cinco materiais enviados já fazem parte deste pacote, na pasta `docs/`, com os nomes `MSA.pdf` e `Volume-1.pdf` a `Volume-4.pdf`. O botão de escolher PDF continua disponível caso você queira substituir alguma edição localmente.

## Comprovantes de pagamento

A mensalidade pode ser informada ao cadastrar a aluna ou editada em **Dados da Aluna**. A aba **Calendário de Pagamento** fica apenas para marcar cada mês como pago e anexar, visualizar, trocar ou remover o comprovante. Os arquivos ficam no Firebase Storage, com acesso restrito à professora. Para ativar os anexos, crie/ative o Storage no projeto Firebase e publique as regras do arquivo `storage.rules`; as instruções estão no [`LEIA-ME.md`](LEIA-ME.md).

## Configuração e publicação

1. Siga o guia [`LEIA-ME.md`](LEIA-ME.md) para configurar o Firebase Authentication, Firestore e as regras de acesso.
2. Confira `firebase-config.js` e utilize as credenciais do seu projeto Firebase. As regras de `firestore.rules` são essenciais para proteger os dados das alunas.
3. Publique a pasta do projeto em hospedagem estática com HTTPS (por exemplo, Firebase Hosting, Netlify ou GitHub Pages).
4. Ao instalar uma nova versão, o cache do app muda para que o navegador reconheça a atualização.

## Privacidade e backups

Os dados do caderno são sincronizados pelo Firebase conforme as permissões definidas em `firestore.rules`; os anexos usam as permissões de `storage.rules`. Use o botão **Backup** periodicamente e guarde o arquivo JSON em local seguro. Os arquivos dos comprovantes ficam no Storage e não são incorporados ao backup JSON. O arquivo de backup pode conter dados pessoais; não o compartilhe publicamente.
