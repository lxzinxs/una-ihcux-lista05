# 💱 Global Exchange: IHC & UX no Console (Lista 05)

Este repositório marca a conclusão da jornada de exercícios de IHC (Interação Humano-Computador), apresentando o **ConversorExpert**. O projeto é um sistema financeiro em **C# (.NET)** que transcende a lógica matemática para focar na experiência do usuário (UX) dentro do terminal.

---

## 🎯 O Desafio: "Sistema Financeiro"

O objetivo deste projeto final foi implementar um conversor de moedas que aplica três das principais Heurísticas de Nielsen para garantir uma interface informativa e resiliente.

### Heurísticas de IHC Aplicadas:

1.  **Visibilidade do Status do Sistema (1ª Heurística):** O usuário nunca fica no "escuro". Através de mensagens de feedback e simulação de carregamento (`Thread.Sleep`), o sistema informa que está "Conectando ao Banco Central" e "Calculando taxas".
2.  **Prevenção de Erros (5ª Heurística):** Utilização de blocos `try-catch` para capturar entradas inválidas, evitando que o software pare de funcionar caso o usuário digite caracteres não numéricos.
3.  **Estética e Design Minimalista (8ª Heurística):** O uso estratégico de cores (`ConsoleColor.Yellow` para títulos e `Green` para resultados) e separadores visuais cria uma hierarquia de informações clara e agradável.

---

## 🛠️ Tecnologias e Comandos Utilizados

Para configurar este projeto no Windows 11, foram utilizados os seguintes comandos no terminal:

```bash
# Navegação e criação do projeto
cd LabDotnet
dotnet new console -n ConversorExpert
cd ConversorExpert

# Execução do sistema
dotnet run
```

---

## 💻 Destaques do Código (Program.cs)

O "Código Mestre" foca no feedback visual constante para o usuário:

```csharp
// Exemplo de Visibilidade de Status
Console.Write("[SISTEMA]: Calculando taxas");
for(int i = 0; i < 3; i++) { 
    Thread.Sleep(500); 
    Console.Write("."); 
}

// Exemplo de Formatação Estética
Console.ForegroundColor = ConsoleColor.Green;
Console.WriteLine($"VALOR CONVERTIDO: $ {resultado:F2} (Dólares)");
```

---

## 📸 Evidência Final

Abaixo, a captura de tela demonstra o "Caminho Feliz" do sistema, exibindo o cabeçalho estilizado, as mensagens de carregamento do sistema e o resultado final formatado com sucesso:

<div align="center">
  <img src="./Captura de tela 2026-03-31 134805.png" alt="Evidência de Conversão com Sucesso" width="100%">
</div>

---
**Desenvolvido por Lucas Nery Miranda**
*Estudante de Ciência da Computação - UNA Contagem*
