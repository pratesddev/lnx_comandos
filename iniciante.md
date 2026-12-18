# Linux: comandos essenciais

Cheat sheet de referência rápida para o terminal Linux: navegação, arquivos, leitura, usuários e permissões.

---

## Anatomia de um comando

```bash
ls -l /home
#  │  │    └── argumento: sobre o quê agir
#  │  └─────── opção: como fazer
#  └────────── comando: o que fazer
```

- Espaços separam as partes.
- Maiúsculas e minúsculas fazem diferença: `ls` funciona, `LS` não.
- Quase todo comando aceita `--help` com um resumo de uso.

## Navegação

| Comando | Descrição |
| --- | --- |
| `pwd` | Mostra o diretório atual |
| `ls` | Lista o conteúdo da pasta atual |
| `ls -l` | Lista em formato detalhado |
| `ls -a` | Inclui arquivos ocultos |
| `ls -la` | Detalhes e ocultos juntos |
| `cd PASTA` | Entra na pasta |
| `cd ..` | Sobe um nível |
| `cd ~` ou `cd` | Vai para o diretório pessoal |
| `cd /` | Vai para a raiz do sistema |

Atalhos de caminho: `/` raiz · `~` diretório pessoal · `.` pasta atual · `..` pasta acima.
Caminho absoluto começa em `/` e vale de qualquer lugar. Caminho relativo parte de onde você está.

## Arquivos e pastas

| Comando | Descrição |
| --- | --- |
| `mkdir PASTA` | Cria um diretório |
| `mkdir -p A/B/C` | Cria o caminho inteiro de uma vez |
| `touch ARQUIVO` | Cria um arquivo vazio (se existir, só atualiza a data) |
| `cp ORIGEM DESTINO` | Copia um arquivo |
| `cp -r PASTA DESTINO` | Copia uma pasta inteira |
| `mv ORIGEM DESTINO` | Move ou renomeia |

> `cp` e `mv` substituem o destino sem perguntar. Confira com `ls` antes.

## Ler arquivos

| Comando | Descrição |
| --- | --- |
| `cat ARQUIVO` | Mostra o arquivo inteiro (indicado para arquivos curtos) |
| `less ARQUIVO` | Navega por telas; `q` sai |
| `head -n N ARQUIVO` | Primeiras N linhas |
| `tail -n N ARQUIVO` | Últimas N linhas (útil em logs) |

## Usuários

| Comando | Descrição |
| --- | --- |
| `whoami` | Mostra o usuário atual |
| `id` | Mostra uid, gid e grupos |
| `id root` | Identidade do root (uid 0) |

O prompt termina em `$` para usuário comum e em `#` para administrador.

## Permissões

Leitura de uma linha do `ls -l`:

```text
-  rwx  r-x  r--
│   │    │    └── outros
│   │    └─────── grupo
│   └──────────── dono
└──────────────── tipo (- arquivo, d diretório)
```

Valores: `r` leitura = 4 · `w` escrita = 2 · `x` execução = 1.

| Comando | Descrição |
| --- | --- |
| `chmod u+x ARQUIVO` | Dono pode executar |
| `chmod u-w ARQUIVO` | Tira a escrita do dono |
| `chmod g+w ARQUIVO` | Grupo pode escrever |
| `chmod o-r ARQUIVO` | Outros não leem |
| `chmod 644 ARQUIVO` | Dono edita; todos leem |
| `chmod 640 ARQUIVO` | Dono edita; grupo lê; outros nada |
| `chmod 600 ARQUIVO` | Só o dono lê e escreve |
| `chmod 755 ARQUIVO` | Dono faz tudo; demais leem e executam |

| Número | 7 | 6 | 5 | 4 | 0 |
| --- | --- | --- | --- | --- | --- |
| Permissões | `rwx` | `rw-` | `r-x` | `r--` | `---` |

## sudo

| Comando | Descrição |
| --- | --- |
| `sudo COMANDO` | Executa um comando como administrador |

Use só quando necessário. Antes de apertar Enter, pergunte: o que isso faz? De onde veio? Preciso mesmo de `sudo`?

## Ajuda e atalhos

| Comando / tecla | Descrição |
| --- | --- |
| `COMANDO --help` | Resumo de uso |
| `Tab` | Completa nomes de arquivos e pastas |
| `Seta para cima` | Traz o comando anterior |
| `clear` | Limpa a tela |

## Antes do Enter

1. Onde estou? (`pwd`)
2. O que há aqui e no destino? (`ls`)
3. Origem primeiro, destino depois.
4. Maiúsculas, minúsculas e espaços estão corretos?
5. Depois, confira o resultado com `ls`.
