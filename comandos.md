# Guia de Comandos Linux

Referência dos comandos Linux mais importantes, agrupados por categoria, com uma explicação simples de cada um.

> Dica: para ver a ajuda de qualquer comando, use `man comando` (manual completo) ou `comando --help` (resumo rápido).

---

## 1. Navegação

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `pwd` | Mostra o diretório atual. | `pwd` |
| `ls` | Lista arquivos e pastas. | `ls -la` |
| `cd` | Muda de diretório. | `cd /home/usuario` |
| `tree` | Mostra a estrutura de pastas em formato de árvore. | `tree -L 2` |
| `clear` | Limpa a tela do terminal. | `clear` |

## 2. Arquivos e diretórios

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `mkdir` | Cria uma pasta. | `mkdir -p projetos/site` |
| `rmdir` | Remove uma pasta vazia. | `rmdir pasta` |
| `touch` | Cria um arquivo vazio ou atualiza a data dele. | `touch index.html` |
| `cp` | Copia arquivos ou pastas. | `cp -r origem/ destino/` |
| `mv` | Move ou renomeia. | `mv antigo.txt novo.txt` |
| `rm` | Remove arquivos ou pastas (sem lixeira). | `rm -r pasta/` |
| `ln` | Cria links (atalhos). | `ln -s /caminho/real atalho` |
| `file` | Mostra o tipo de um arquivo. | `file imagem.png` |
| `stat` | Mostra detalhes do arquivo (tamanho, datas, permissões). | `stat arquivo.txt` |
| `basename` | Extrai o nome do arquivo de um caminho. | `basename /a/b/c.txt` |
| `dirname` | Extrai a pasta de um caminho. | `dirname /a/b/c.txt` |

## 3. Visualização de arquivos

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `cat` | Exibe o conteúdo de um arquivo. | `cat arquivo.txt` |
| `less` | Exibe o arquivo página por página. | `less log.txt` |
| `more` | Versão mais simples do `less`. | `more log.txt` |
| `head` | Mostra as primeiras linhas. | `head -n 10 arquivo.txt` |
| `tail` | Mostra as últimas linhas (`-f` acompanha em tempo real). | `tail -f /var/log/syslog` |
| `wc` | Conta linhas, palavras e caracteres. | `wc -l arquivo.txt` |
| `nl` | Exibe o arquivo com linhas numeradas. | `nl arquivo.txt` |

## 4. Busca

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `find` | Procura arquivos por nome, tipo, tamanho, data, etc. | `find . -name "*.css"` |
| `locate` | Busca rápida de arquivos por nome em um índice. | `locate nginx.conf` |
| `which` | Mostra onde está o executável de um comando. | `which python3` |
| `whereis` | Localiza binário, código-fonte e manual. | `whereis bash` |
| `grep` | Procura texto dentro de arquivos. | `grep -rn "erro" .` |
| `type` | Mostra como o shell interpreta um comando. | `type ls` |

## 5. Edição e processamento de texto

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `nano` | Editor de texto simples no terminal. | `nano arquivo.txt` |
| `vim` | Editor de texto avançado e muito popular. | `vim arquivo.txt` |
| `echo` | Exibe um texto (ou escreve em arquivo com `>`). | `echo "Olá" > oi.txt` |
| `printf` | Exibe texto formatado. | `printf "%s\n" "Olá"` |
| `sort` | Ordena linhas. | `sort nomes.txt` |
| `uniq` | Remove linhas repetidas consecutivas. | `sort a.txt \| uniq` |
| `cut` | Extrai colunas ou campos de um texto. | `cut -d',' -f1 dados.csv` |
| `tr` | Substitui ou remove caracteres. | `tr 'a-z' 'A-Z'` |
| `sed` | Edita texto com regras (ex.: substituir). | `sed 's/velho/novo/g' arq.txt` |
| `awk` | Processa texto por colunas, como uma mini linguagem. | `awk '{print $1}' arq.txt` |
| `diff` | Compara dois arquivos. | `diff a.txt b.txt` |
| `tee` | Mostra a saída na tela e salva em arquivo ao mesmo tempo. | `ls \| tee lista.txt` |
| `xargs` | Transforma a saída de um comando em argumentos de outro. | `find . -name "*.tmp" \| xargs rm` |

## 6. Permissões e usuários

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `chmod` | Altera permissões de arquivos. | `chmod 755 script.sh` |
| `chown` | Altera o dono de um arquivo. | `chown usuario:grupo arq.txt` |
| `chgrp` | Altera o grupo de um arquivo. | `chgrp dev arq.txt` |
| `sudo` | Executa um comando como administrador. | `sudo apt update` |
| `su` | Troca de usuário. | `su - outrousuario` |
| `whoami` | Mostra o usuário atual. | `whoami` |
| `id` | Mostra o ID e os grupos do usuário. | `id` |
| `useradd` | Cria um usuário. | `sudo useradd -m ana` |
| `usermod` | Modifica um usuário (ex.: adicionar a um grupo). | `sudo usermod -aG sudo ana` |
| `userdel` | Remove um usuário. | `sudo userdel ana` |
| `passwd` | Altera a senha. | `passwd` |
| `groups` | Lista os grupos do usuário. | `groups` |

## 7. Processos e sistema

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `ps` | Lista processos em execução. | `ps aux` |
| `top` | Monitora processos e uso de recursos em tempo real. | `top` |
| `htop` | Versão mais amigável do `top` (precisa instalar). | `htop` |
| `kill` | Encerra um processo pelo PID. | `kill 1234` |
| `killall` | Encerra processos pelo nome. | `killall firefox` |
| `pkill` | Encerra processos por padrão de nome. | `pkill -f node` |
| `bg` / `fg` | Envia um processo para segundo plano / traz de volta. | `fg %1` |
| `jobs` | Lista tarefas em segundo plano do terminal. | `jobs` |
| `nohup` | Mantém um comando rodando mesmo após fechar o terminal. | `nohup ./script.sh &` |
| `systemctl` | Gerencia serviços (iniciar, parar, habilitar). | `sudo systemctl restart nginx` |
| `journalctl` | Consulta os logs do sistema. | `journalctl -u nginx` |
| `uname` | Mostra informações do kernel e do sistema. | `uname -a` |
| `uptime` | Mostra há quanto tempo o sistema está ligado. | `uptime` |
| `date` | Mostra data e hora. | `date` |
| `hostname` | Mostra o nome da máquina. | `hostname` |
| `history` | Lista os comandos digitados anteriormente. | `history` |
| `reboot` / `shutdown` | Reinicia / desliga o sistema. | `sudo shutdown -h now` |
| `crontab` | Agenda tarefas automáticas. | `crontab -e` |

## 8. Disco e memória

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `df` | Mostra o espaço livre e usado nos discos. | `df -h` |
| `du` | Mostra o tamanho de pastas e arquivos. | `du -sh pasta/` |
| `free` | Mostra o uso de memória RAM. | `free -h` |
| `lsblk` | Lista discos e partições. | `lsblk` |
| `mount` | Monta um dispositivo ou partição. | `sudo mount /dev/sdb1 /mnt` |
| `umount` | Desmonta um dispositivo. | `sudo umount /mnt` |
| `fdisk` | Gerencia partições de disco. | `sudo fdisk -l` |
| `lscpu` | Mostra informações do processador. | `lscpu` |
| `lsusb` / `lspci` | Lista dispositivos USB / PCI. | `lsusb` |

## 9. Rede

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `ping` | Testa a conexão com um host. | `ping google.com` |
| `ip` | Mostra e configura interfaces de rede. | `ip a` |
| `ifconfig` | Versão antiga do `ip` (pode precisar instalar). | `ifconfig` |
| `ss` | Mostra conexões e portas abertas. | `ss -tulpn` |
| `netstat` | Versão antiga do `ss`. | `netstat -tulpn` |
| `curl` | Faz requisições HTTP e baixa conteúdo. | `curl https://exemplo.com` |
| `wget` | Baixa arquivos da internet. | `wget https://site.com/arq.zip` |
| `ssh` | Conecta a outra máquina com segurança. | `ssh usuario@192.168.0.10` |
| `scp` | Copia arquivos entre máquinas via SSH. | `scp arq.txt user@host:/tmp` |
| `rsync` | Sincroniza arquivos e pastas (local ou remoto). | `rsync -av origem/ destino/` |
| `traceroute` | Mostra o caminho dos pacotes até um destino. | `traceroute google.com` |
| `nslookup` / `dig` | Consulta DNS. | `dig exemplo.com` |
| `nmap` | Varre portas e hosts na rede. | `nmap 192.168.0.1` |

## 10. Pacotes (Debian/Ubuntu)

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `apt update` | Atualiza a lista de pacotes disponíveis. | `sudo apt update` |
| `apt upgrade` | Atualiza os pacotes instalados. | `sudo apt upgrade` |
| `apt install` | Instala um programa. | `sudo apt install git` |
| `apt remove` | Remove um programa. | `sudo apt remove git` |
| `apt autoremove` | Remove dependências que não são mais usadas. | `sudo apt autoremove` |
| `apt search` | Busca pacotes. | `apt search nginx` |
| `dpkg` | Instala ou gerencia pacotes `.deb`. | `sudo dpkg -i app.deb` |
| `snap` | Gerencia pacotes Snap. | `sudo snap install code` |

> Em outras distribuições: Fedora usa `dnf`, Arch usa `pacman`, openSUSE usa `zypper`.

## 11. Compactação e arquivamento

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `tar` | Agrupa e/ou compacta arquivos. | `tar -czf backup.tar.gz pasta/` |
| `gzip` / `gunzip` | Compacta / descompacta arquivos `.gz`. | `gzip arquivo.txt` |
| `zip` | Cria arquivos `.zip`. | `zip -r projeto.zip pasta/` |
| `unzip` | Extrai arquivos `.zip`. | `unzip projeto.zip` |

> Para extrair um `.tar.gz`: `tar -xzf backup.tar.gz`

## 12. Variáveis, atalhos e shell

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `export` | Define uma variável de ambiente. | `export PATH=$PATH:/meu/bin` |
| `env` | Lista as variáveis de ambiente. | `env` |
| `alias` | Cria um atalho para um comando. | `alias ll='ls -la'` |
| `source` | Executa um arquivo de script no shell atual. | `source ~/.bashrc` |
| `man` | Abre o manual de um comando. | `man grep` |
| `exit` | Fecha o terminal ou a sessão. | `exit` |
| `sleep` | Espera alguns segundos. | `sleep 5` |
| `watch` | Repete um comando a cada intervalo. | `watch -n 2 df -h` |

## 13. Ferramentas de desenvolvimento

| Comando | Explicação | Exemplo |
| --- | --- | --- |
| `git` | Controle de versão de código. | `git commit -m "msg"` |
| `make` | Executa tarefas de compilação definidas em um `Makefile`. | `make` |
| `python3` | Executa scripts Python. | `python3 app.py` |
| `node` / `npm` | Executa JavaScript / gerencia pacotes Node. | `npm install` |
| `docker` | Gerencia contêineres. | `docker ps` |

---

## Operadores úteis do terminal

| Símbolo | O que faz | Exemplo |
| --- | --- | --- |
| `\|` (pipe) | Envia a saída de um comando para outro. | `ls \| grep ".txt"` |
| `>` | Redireciona a saída para um arquivo (sobrescreve). | `ls > lista.txt` |
| `>>` | Redireciona a saída, adicionando ao final do arquivo. | `echo "oi" >> log.txt` |
| `<` | Usa um arquivo como entrada. | `sort < nomes.txt` |
| `&&` | Executa o próximo comando só se o anterior der certo. | `mkdir a && cd a` |
| `;` | Executa comandos em sequência. | `cd /tmp; ls` |
| `&` | Executa o comando em segundo plano. | `./script.sh &` |
| `*` | Coringa: qualquer sequência de caracteres. | `rm *.log` |
| `~` | Atalho para a pasta do usuário. | `cd ~` |
| `.` / `..` | Pasta atual / pasta acima. | `cd ..` |

## Atalhos de teclado do terminal

| Atalho | O que faz |
| --- | --- |
| `Tab` | Autocompleta comandos e nomes de arquivos. |
| `Ctrl + C` | Interrompe o comando em execução. |
| `Ctrl + L` | Limpa a tela. |
| `Ctrl + R` | Busca no histórico de comandos. |
| `Ctrl + A` / `Ctrl + E` | Vai para o início / fim da linha. |
| `Ctrl + D` | Encerra a sessão (fim de entrada). |
| `↑` / `↓` | Navega pelos comandos anteriores. |

## Dicas rápidas

- Cuidado com `rm -rf`: ele apaga sem pedir confirmação e **não tem lixeira**.
- Use `sudo` só quando necessário e evite rodar tudo como administrador.
- Combine comandos com pipes (`|`) para resolver tarefas complexas com ferramentas simples.
- Use `Tab` o tempo todo: economiza digitação e evita erros de nome.
- Antes de usar um comando desconhecido, leia `man comando` ou `comando --help`.
