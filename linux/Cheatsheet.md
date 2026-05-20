# 🧠 Linux para DevOps — Cheatsheet Prática

---

## 1.Navegação e Arquivos

```bash
pwd        # ⭐ MOSTRA O DIRETÓRIO ATUAL (onde você está no sistema)
ls         # ⭐ LISTA ARQUIVOS E PASTAS DO DIRETÓRIO ATUAL
ls -l      # ⚡ LISTA DETALHADA (permissões, dono, tamanho, data)
ls -a      # ⚡ MOSTRA ARQUIVOS OCULTOS (começam com .)
cd         # ⭐ NAVEGA ENTRE DIRETÓRIOS
mkdir      # ⭐ CRIA DIRETÓRIOS (pastas)
touch      # ⚡ CRIA ARQUIVOS VAZIOS
cp         # ⭐ COPIA ARQUIVOS OU DIRETÓRIOS
mv         # ⭐ MOVE OU RENOMEIA ARQUIVOS/DIRETÓRIOS
rm         # ⭐ REMOVE ARQUIVOS
rm -rf     # ⚠️ REMOVE DIRETÓRIOS RECURSIVAMENTE (CUIDADO: DESTRUTIVO)
```

## 2.Leitura de Arquivos / Logs

```bash
cat        # ⭐ MOSTRA CONTEÚDO DO ARQUIVO NA TELA
less       # ⭐ LEITURA PAGINADA (ideal para arquivos grandes)
head       # ⚡ MOSTRA AS PRIMEIRAS LINHAS
tail       # ⭐ MOSTRA AS ÚLTIMAS LINHAS
tail -f    # ⭐ MONITORA LOG EM TEMPO REAL (ESSENCIAL EM DEVOPS)
```

## 3.Filtros (TEXT PROCESSING — MUITO IMPORTANTE)

```bash
grep       # ⭐ FILTRA TEXTO POR PALAVRAS OU PADRÕES
cut        # ⚡ CORTA COLUNAS DE TEXTO
awk        # 🔹 PROCESSAMENTO AVANÇADO DE TEXTO (nível intermediário)
sort       # ⚡ ORDENA LINHAS
uniq       # ⚡ REMOVE LINHAS DUPLICADAS (normalmente com sort antes)
```
## 4.Pipe e Redirecionamento (CORE DO LINUX)

```bash
|          # ⭐ PIPE: conecta saída de um comando à entrada de outro
>          # ⭐ SOBRESCREVE ARQUIVO COM SAÍDA
>>         # ⭐ ADICIONA NO FINAL DO ARQUIVO
2>         # ⭐ REDIRECIONA ERROS (stderr) PARA ARQUIVO
&>         # ⚡ REDIRECIONA SAÍDA + ERRO PARA O MESMO ARQUIVO
```
## 5.Processos (MUITO IMPORTANTE EM DEVOPS)

```bash
ps aux     # ⭐ LISTA TODOS OS PROCESSOS DO SISTEMA
top        # ⭐ MONITORAMENTO EM TEMPO REAL
kill       # ⭐ FINALIZA PROCESSO VIA PID
kill -9    # ⚠️ FORÇA FINALIZAÇÃO (IMEDIATO, SEM LIMPEZA)
jobs       # ⚡ LISTA PROCESSOS EM BACKGROUND
bg         # ⚡ ENVIA PROCESSO PARA BACKGROUND
fg         # ⚡ TRAZ PROCESSO PARA FOREGROUND
```
## 6.Permissões (SEGURANÇA DO SISTEMA)

```bash
chmod      # ⭐ ALTERA PERMISSÕES DE ARQUIVOS
chown      # ⭐ ALTERA DONO DO ARQUIVO
ls -l      # ⭐ MOSTRA PERMISSÕES (rwx)
```
## 7.Rede (ESSENCIAL DEVOPS REAL)

```bash
curl       # ⭐ FAZ REQUISIÇÕES HTTP (TESTE DE API)
curl -I    # ⚡ MOSTRA APENAS HEADERS DA RESPOSTA
wget       # ⚡ BAIXA ARQUIVOS DA INTERNET
ping       # ⭐ TESTA CONECTIVIDADE COM HOST
ss -tuln   # ⭐ LISTA PORTAS ABERTAS NO SISTEMA
netstat    # 🔹 (LEGACY) substituído por ss
```
## 8.Compressão / Arquivos

```bash
tar        # ⭐ EMPACOTA/DESCOMPACTA ARQUIVOS
gzip       # ⚡ COMPRESSÃO DE ARQUIVOS
unzip      # ⚡ DESCOMPACTA .zip
```
## 9.Automação (BASE DEVOPS)

```bash
bash script.sh   # ⭐ EXECUTA SCRIPTS SHELL
cron             # ⭐ AGENDAMENTO DE TAREFAS
crontab -e       # ⭐ EDITA AGENDADOR
export VAR=1     # ⚡ DEFINE VARIÁVEIS DE AMBIENTE
```
