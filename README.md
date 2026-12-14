# OS4V

> ### [⬇ Baixar o OS4V](https://openscienceengineering.github.io/OS4V-Releases/)
> A página de download tem os botões para Windows e Linux e o passo a passo de
> instalação: **https://openscienceengineering.github.io/OS4V-Releases/**

O **OS4V** é o programa que controla os equipamentos de imagem hiperespectral da
OpenScience, tanto os de escala macro quanto os microscópicos. É o mesmo
programa para todos: ao abrir, ele reconhece sozinho os módulos do seu
equipamento (a câmera, a iluminação e, se houver, a esteira ou a CNC) e mostra
só o que você tem. Não é preciso configurar nada para dizer qual é o seu
modelo.

Nesta página você baixa o programa, instala e mantém tudo atualizado.

## Baixar

**[Clique aqui para ir à versão mais recente](../../releases/latest)** e, no fim
da página, em **Assets**, clique no arquivo do seu sistema:

- **Windows:** o arquivo que termina em `.exe`
- **Linux:** o arquivo que termina em `.AppImage`

## Instalar no Windows

1. Abra o arquivo que você baixou.
2. O Windows deve mostrar uma tela azul dizendo *"O Windows protegeu o seu PC"*.
   Isso é normal com programas novos e não quer dizer que haja algo errado.
   Clique em **Mais informações** e depois em **Executar assim mesmo**.
3. Siga o assistente de instalação e aceite quando o Windows pedir permissão.
   Se a sua câmera for ligada por USB, deixe marcada a opção do driver da
   câmera, que já vem marcada.

Se você já tem o OS4V instalado, **não precisa desinstalar antes**. Basta
instalar por cima. Suas imagens, calibrações e gabaritos de macro continuam
onde estavam.

Se o antivírus bloquear o arquivo, libere-o no próprio antivírus e tente de
novo.

## Instalar no Linux

No Linux o OS4V é um arquivo só, que não precisa de instalação. Mas antes do
primeiro uso o computador precisa de dois ajustes, feitos uma única vez. Se
você não está acostumado com o Terminal, peça ajuda ao responsável pela
informática.

**1. Deixe o arquivo pronto para abrir.** Guarde o arquivo baixado na sua pasta
pessoal (não em pendrive nem em pasta compartilhada). Clique com o botão
direito nele, vá em **Propriedades → Permissões** e marque **Permitir executar
como programa**. Depois é só dar dois cliques.

**2. Dê ao seu usuário acesso ao equipamento.** Sem este passo o OS4V não
encontra a iluminação, a esteira nem a CNC: parece que os cabos estão
desligados. Abra o Terminal, cole a linha abaixo, aperte Enter e digite sua
senha:

```
sudo usermod -aG dialout $USER
```

Depois **saia da sua conta e entre de novo** (ou reinicie o computador).

**3. Só se a sua câmera for Baumer ligada por USB.** Abra o Terminal na pasta
onde está o arquivo e cole, trocando `<versão>` pelo número da versão
(por exemplo `0.4.6`):

```
./OS4V-<versão>-x86_64.AppImage --appimage-extract
sudo cp squashfs-root/usr/share/os4v/99-baumer-cameras.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
rm -rf squashfs-root
```

Câmeras ligadas por cabo de rede não precisam deste passo.

<details>
<summary>Para a equipe de informática: requisitos e problemas comuns</summary>

- Distribuições suportadas: Ubuntu 22.04 ou mais recente, Debian 12+,
  Fedora 36+ (o pacote é compilado em Ubuntu 22.04, glibc 2.35).
- Se o AppImage não abrir por falta de FUSE 2, rode com
  `--appimage-extract-and-run`.
- Câmera GigE: libere o GVCP (UDP 3956) no firewall para a interface da câmera
  e aumente `net.core.rmem_max`. Sem isso a câmera aparece como "não
  encontrada" ou perde quadros, sem mensagem de erro.
- O app precisa poder escrever na pasta onde o AppImage está, porque é lá que
  ele se substitui ao atualizar.

</details>

## Atualizações

O OS4V avisa sozinho quando sai uma versão nova. Ao abrir o programa, aparece
um aviso ao lado do número da versão, com um botão para atualizar ali mesmo.
Se o computador estiver sem internet, nada aparece e o programa funciona
normalmente.

- Para conferir na hora, use o link **Procurar atualizações**.
- O botão **Depois** esconde o aviso daquela versão. Quando sair a próxima, você
  é avisado de novo.

## Voltar para uma versão anterior

Todas as versões antigas continuam em [Releases](../../releases). Baixe a que
você quer e instale por cima da atual. Seus dados não são afetados.

## Se algo der errado

Fale com a OpenScience e mande junto:

1. **O número da versão**, que aparece na janela do OS4V, perto do nome do
   programa.
2. **Os arquivos de registro do programa**, que anotam tudo o que o OS4V fez e
   são o que nos permite entender o problema. Ficam na pasta abaixo, com o nome
   `application.log` (e, se existirem, `application.log.1`,
   `application.log.2`…). Na dúvida, mande todos.
   - Windows: `C:\OS4V\`
   - Linux: `~/.local/share/OpenScience/OS4V/` (a pasta `.local` fica
     escondida dentro da sua pasta pessoal; aperte **Ctrl+H** para mostrá-la)

## Licença

O OS4V é software da OpenScience. Os termos de uso são instalados junto com o
programa, em `C:\OS4V\LICENSE.txt`. Os componentes de terceiros que ele usa e
suas licenças estão listados em `C:\OS4V\THIRD-PARTY-NOTICES.txt`.
