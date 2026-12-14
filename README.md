# JurisCalc RO

Calculadora judicial independente, inicialmente voltada à Justiça Estadual de Rondônia. Projeto idealizado pelo advogado Wilson Ribeiro. Os requisitos e as decisões de projeto estão em [PROJETO.md](PROJETO.md).

## Preparação no Windows

Na pasta do projeto, confira o Git portátil, o Node.js e o npm.

```powershell
.\.tools\git\cmd\git.exe --version
node --version
npm.cmd --version
```

Se o Git estiver instalado no Windows e disponível no PowerShell, também é possível usar `git --version`. Para iniciar o repositório local usando a cópia portátil, execute uma vez na pasta do projeto:

```powershell
.\.tools\git\cmd\git.exe init -b main
```

O protótipo roda diretamente no navegador. Para abrir o arquivo a partir da pasta do projeto, execute:

```powershell
Invoke-Item -LiteralPath .\prototipo\index.html
```

## Conferência do protótipo

1. Selecione **Carregar exemplo anônimo** e depois **Calcular e salvar nova versão**.
2. Confira se o demonstrativo exibe **R$ 86.027,22**. O memorial registra **R$ 86.027,21** para o demonstrativo histórico. A diferença de um centavo está pendente de investigação.
3. Altere a data final e confira se o fator manual da parcela é apagado. Tente recalcular para verificar que o fator precisa ser preenchido.

O [protótipo 0.2](prototipo/index.html) é experimental. O roteiro acima serve para conferir seu comportamento. A validação jurídica e os testes automatizados serão feitos no motor de cálculo da aplicação.

## Desenvolvimento e publicação

A primeira etapa prevista é um motor de cálculo separado da interface, com aritmética decimal, fatores manuais com fonte identificada e testes com dados fictícios ou anonimizados. A grade editável será a interface principal para lançamentos.

A hospedagem pública depende de validação e autorização do idealizador. O comando de publicação será documentado quando a hospedagem for configurada. Use dados fictícios ou anonimizados no repositório e mantenha segredos, chaves de recuperação e arquivos com dados de processos fora do Git.
