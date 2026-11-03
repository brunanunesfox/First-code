algoritmo "VerificacaoStorageBackup"
// Disciplina : Algoritmos e Lógica de Programação
// Professor : Equipe de Infraestrutura 
// Descrição : Verifica se o storage disponível comporta a política de backup adotada.
// Autor(a) : Estudante
// Data atual : 02/11/2026
var
  // Declaração de variáveis
  volumeDiarioGB : real
  diasRetencao : inteiro
  capacidadeStorageTB : real
  espacoNecessarioGB : real
  capacidadeStorageGB : real

inicio
  // Leitura das informações de entrada 
  escreval("Iforme o volume de dados gerados por dia (em GB): ")
  leia(volumeDiarioGB)

  escreval("Informe o número de dias de retenção exigido pela política: ")
  leia(diasRetencao)

  escreval("Informe a capacidade total do storage (em TB): ")
  leia(capacidadeStorageTB)

  // Cálculo do espaço necessário para o período de retenção (em GB) 
  espacoNecessarioGB <- volumeDiarioGB * diasRetencao

  // Conversão da capacidade do storage de Terabytes para Gigasbytes (1 TB = 1024 GB)
  capacidadeStorageGB <- capacidadeStorageTB * 1024

  // Exibe o espaço necessário na tela 
  escreval("------------------")
  escreval("Espaço necessário para o backup: ", espacoNecessarioGB:1:2, " GB")
  escreval("------------------")

  // Comparação entre o espaço necessário e a caácidade disponível
  se (espacoNecessarioGB <= capacidadeStorageGB) entao
    escreval("CAPACIDADE SUFICIENTE")
  senao
    escreval("CAPACIDADE INSUFICIENTE")
  fimse

  fimalgoritmo
