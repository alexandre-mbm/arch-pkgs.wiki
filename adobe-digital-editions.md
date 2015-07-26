# Instalar

```console
$ yaourt -S adobe-digital-editions
```

Durante instalação será necessáriio responder o nome do usuário para quem o ADE está sendo instalado. O momento será mais ou menos assim:

```
.
..
...
Install procedure

Users possessing HOME: alberto alexandre
Who are you?
alexandre

OK, alexandre! Continuing...
...
..
.
```

Nos instantes seguintes, o _wizard_ do instalador deverá ser satisfeito como segue:

![1 Tela de aceitação do contrato de licença de software](img/adobe-digital-editions/01-license.png)

![2 Tela de confirmação do diretório de instalação](img/adobe-digital-editions/03-path.png)

![3 Tela de confirmação das opções a serem instaladas](img/adobe-digital-editions/02-options.png)

![4 Tela de progresso com o botão "Fechar"](img/adobe-digital-editions/04-progress.png)

O **Adobe Digital Editions 4.0** recém instalado será executado. Ao mesmo tempo, muita informação textual mostrada no Console. Após um teste breve, você deverá fechar o programa para que o instalação seja finalizada.

![5 Tela do Adobe Digital Editions 4.0 executado pela primeira vez](img/adobe-digital-editions/05-test.png)

É provável que, diferentemente do que é visto acima, você só tenha um livro, o de demonstração.

# Remover

Exemplo:

```console
$ yaourt -R adobe-digital-editions
verificando dependências...

Pacotes (1) adobe-digital-editions-4.0.3-3

Tamanho total removido:  8,08 MiB

:: Deseja remover estes pacotes? [S/n] s
(1/1) removendo adobe-digital-editions                                      [###########################################] 100%
/tmp/alpm_zG5R2f/.INSTALL: line 1: /tmp/adobe-digital-editions.PKGBUILD: Arquivo ou diretório não encontrado
If above exists a error with the directory /tmp, this is normal.

Uninstall procedure

Users possessing HOME: alberto alexandre
Who are you?
alexandre

OK, alexandre! Continuing...

fixme:heap:RtlSetHeapInformation (nil) 1 (nil) 0 stub
fixme:process:SetProcessDEPPolicy (1): stub
fixme:heap:RtlSetHeapInformation (nil) 1 (nil) 0 stub
fixme:exec:SHELL_execute flags ignored: 0x00000100
fixme:exec:SHELL_execute flags ignored: 0x00004100
err:winediag:schan_imp_init Failed to load libgnutls, secure connections will not be available.
fixme:heap:RtlSetHeapInformation (nil) 1 (nil) 0 stub
fixme:process:SetProcessDEPPolicy (1): stub
fixme:heap:RtlSetHeapInformation (nil) 1 (nil) 0 stub
fixme:exec:SHELL_execute flags ignored: 0x00000100
err:exec:shellex_load_object_and_run failed to get data object

Extra instructions:
  If prefer, undo 'winetricks -q corefonts dotnet40 msxml3';
  try uninstall them by using wincfg.
```

Após a mensagem "**OK, {FULANO}! Continuing...**" você é apresentando ao _wizard_ de remoção do software. Conclua-o para uma desinstalação bem sucedida.
