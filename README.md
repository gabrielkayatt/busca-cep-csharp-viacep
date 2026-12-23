# Busca CEP (C# Windows Forms + API ViaCEP)

Aplicação desktop em **C# Windows Forms (.NET Framework 4.7.2)** que consulta endereços em tempo real através da API pública **ViaCEP**, preenchendo automaticamente logradouro, complemento, bairro, cidade e UF.

## Principais Recursos

- Consulta de CEP via requisição HTTP GET (`https://viacep.com.br/ws/{cep}/json/`)
- Acionamento automático ao pressionar **Enter** ou sair do campo (`Leave`)
- Preenchimento automático dos campos de endereço e foco direto no campo de número
- Tratamento de erros para CEP inválido, CEP não encontrado ou servidor indisponível

## Tecnologias Utilizadas

- C# / .NET Framework 4.7.2
- Windows Forms
- `System.Net.HttpWebRequest` / Expressões Regulares (`Regex`)
- API REST ViaCEP
- Visual Studio

## Pré-requisitos

- Windows com Visual Studio (suporte a .NET Framework 4.7.2)
- Conexão com a internet para consultar a API do ViaCEP

## Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/gabrielkayatt/busca-cep-csharp-viacep.git
   ```
2. Abra `BuscaCEP/BuscaCEP.slnx` (ou `BuscaCEP/BuscaCEP.csproj`) no Visual Studio.
3. Pressione **F5** para compilar e executar.
4. Digite um CEP válido (ex.: `01001000`) e pressione **Enter** ou clique fora do campo.

## Estrutura do Projeto

```text
05-BuscaCEP/
└── BuscaCEP/
    ├── Telas/
    │   └── frmPrincipal.cs   # Lógica de consulta ViaCEP e preenchimento do formulário
    ├── BuscaCEP.csproj       # Arquivo do projeto .NET
    ├── BuscaCEP.slnx         # Solução Visual Studio
    └── Program.cs            # Ponto de entrada da aplicação
```

## Licença

Projeto desenvolvido para fins de estudo e portfólio.
