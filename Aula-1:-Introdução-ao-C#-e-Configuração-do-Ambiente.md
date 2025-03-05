# **Aula 1: Introdução ao C# e Configuração do Ambiente**

## **1. Introdução ao C#**
C# (pronunciado "C Sharp") é uma linguagem de programação moderna, orientada a objetos e fortemente tipada, desenvolvida pela Microsoft. Ela é amplamente utilizada para o desenvolvimento de aplicativos, incluindo jogos, softwares empresariais e aplicações web.

### **Por que aprender C#?**
- É uma linguagem versátil e utilizada em diversas áreas da programação.
- Tem uma sintaxe clara e amigável para iniciantes.
- É a principal linguagem da plataforma .NET, que oferece inúmeras bibliotecas e ferramentas.
- É usada no desenvolvimento de jogos, especialmente com a Unity.

---

## **2. Instalando o Ambiente de Desenvolvimento**

Olá, pessoal! Tudo bem?

Para programar em C#, precisamos de um ambiente adequado. Vamos instalar as ferramentas necessárias. Eu, particularmente, gosto de utilizar o Visual Studio, pois é uma ferramenta mais completa. Ou seja, basta instalar e usar, sem a necessidade de adicionar vários plugins para ativar funcionalidades extras. No entanto, o Visual Studio Code é uma opção mais leve e permite uma incrível personalização, tornando-se altamente adaptável.

Que tal experimentar? Instale os dois e descubra qual você prefere!

### **2.1. Instalando o Visual Studio**
O Visual Studio é um dos IDEs mais completos para desenvolvimento em C#.

1. Acesse o site oficial: [https://visualstudio.microsoft.com/](https://visualstudio.microsoft.com/)
2. Baixe e instale a versão "Visual Studio Community" (gratuita).
3. Durante a instalação, selecione a opção **"Desenvolvimento com .NET"**.
4. Finalize a instalação e abra o Visual Studio.

### **2.2. Instalando o Visual Studio Code**
O Visual Studio Code (VS Code) é um editor de código leve e poderoso.

1. Acesse o site oficial: [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. Baixe e instale o Visual Studio Code.
3. Abra o VS Code e instale a extensão **C#**:
   - Vá até **Extensions (Ctrl + Shift + X)**.
   - Busque por **C#** e clique em **Instalar**.

Um detalhe: não se esqueça de reiniciar o sistema operacional. Sempre é recomendável fazer isso... a menos que você seja um mago dos computadores e use Linux. 😉

Após reiniciar o sistema operacional abra o terminal (Cmd ou PowerShell) e digite: dotnet --version

Se tudo estiver correto, a versão instalada será exibida. Caso contrário, instale o .NET SDK para poder criar seus programas em C#.

### **2.3. Instalando o .NET SDK**
Para compilar e executar programas em C#, precisamos do .NET SDK.

1. Acesse: [https://dotnet.microsoft.com/download](https://dotnet.microsoft.com/download)
2. Baixe e instale a versão mais recente do .NET SDK.
3. Para verificar a instalação, abra o terminal (Cmd ou PowerShell) e digite: dotnet --version

Se tudo estiver certo, será exibida a versão instalada.

---

## **3. Criando e Executando um Projeto em C#**
Agora que nosso ambiente está configurado, vamos criar um projeto simples.

### **3.1. Criando um Projeto no Visual Studio Code**
1. Abra o terminal no VS Code e digite:
   ```sh
   dotnet new console -o MeuPrimeiroProjeto
   ```
2. Isso criará uma pasta chamada `MeuPrimeiroProjeto` com um projeto de console em C#.
3. Acesse a pasta do projeto:
   ```sh
   cd MeuPrimeiroProjeto
   ```
4. Abra o projeto no VS Code:
   ```sh
   code .
   ```
5. Para rodar o programa, use:
   ```sh
   dotnet run
   ```
   Ele imprimirá "Hello, World!" no console.

### **3.2. Criando um Projeto no Visual Studio**
1. Abra o Visual Studio e clique em **Criar Novo Projeto**.
2. Escolha **Aplicação de Console (.NET Core)** e clique em **Avançar**.
3. Dê um nome ao projeto e clique em **Criar**.
4. No arquivo `Program.cs`, altere o código para:
   ```csharp
   using System;
   
   class Program
   {
       static void Main()
       {
           Console.WriteLine("Olá, mundo!");
       }
   }
   ```
5. Pressione **F5** para executar e ver a saída no console.

---

## **4. Estrutura Básica de um Programa em C#**
Vamos entender o que está acontecendo no código acima:

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Olá, mundo!");
    }
}
```

### **Explicação do Código**
- `using System;` → Importa funcionalidades do sistema.
- `class Program` → Define uma classe chamada `Program`.
- `static void Main()` → Ponto de entrada do programa, onde a execução começa.
- `Console.WriteLine("Olá, mundo!");` → Exibe "Olá, mundo!" no console.

---

## **5. Exercício Prático**
Crie um programa que pergunte o nome do usuário e o cumprimente.

### **Exemplo:**
#### **Entrada:**
```
Qual é o seu nome? João
```
#### **Saída:**
```
Olá, João! Bem-vindo ao mundo do C#!
```

### **Código sugerido:**
```csharp
using System;

class Program
{
    static void Main()
    {
        Console.Write("Qual é o seu nome? ");
        string nome = Console.ReadLine();
        Console.WriteLine($"Olá, {nome}! Bem-vindo ao mundo do C#!");
    }
}
```

---

## **Conclusão**
Nesta aula, aprendemos:
✅ O que é C# e por que usá-lo.  
✅ Como instalar e configurar Visual Studio, VS Code e .NET SDK.  
✅ Como criar e executar um projeto básico.  
✅ A estrutura de um programa em C#.  
✅ Um primeiro exercício prático.  

Agora você está pronto para explorar mais sobre C#! 🚀

