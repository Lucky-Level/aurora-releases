# Fala Aurora

A Aurora é uma assistente por voz, em português, para Windows. Você fala, ela faz no seu computador, confere e mostra o resultado.

**Conhecer e comprar:** https://falaaurora.com

## Instalar

Você precisa da chave que vem com a compra e de um computador assim:

| | Para funcionar bem | Abaixo disso |
|---|---|---|
| **Windows** | 10 ou 11, de 64 bits | Não roda em Windows ARM, Mac nem Linux |
| **Processador** | Intel ou AMD com 4 núcleos ou mais, dos últimos anos | Mais antigo que isso não foi testado |
| **Memória** | 16 GB | Com 8 GB ela abre, mas fica lenta. Com menos, ela avisa e não recomenda |
| **Placa de vídeo** | Dedicada, com 6 GB ou mais | Também funciona, com mais chance de errar ou não terminar algumas tarefas |
| **Disco** | 12 GB livres, de preferência em SSD | Com menos, não instala |
| **Mais** | Internet, microfone e Google Chrome | |

1. Aperte a tecla **Windows**, escreva **powershell** e aperte **Enter**. Não precisa ser como administrador.
2. Copie esta linha, clique dentro da janela com o botão direito do mouse (isso cola) e aperte **Enter**:

```powershell
irm https://github.com/Lucky-Level/aurora-releases/releases/latest/download/instalar.ps1 | iex
```

Se preferir não usar o terminal, baixe o [Instalar-Fala-Aurora.bat](https://github.com/Lucky-Level/aurora-releases/releases/latest/download/Instalar-Fala-Aurora.bat) e abra com dois cliques: ele roda essa mesma linha. O Windows pode mostrar um aviso, porque o arquivo veio da internet.

A linha baixa a versão mais nova, confere se o arquivo chegou inteiro e instala só para o seu usuário. Na primeira vez que abre, a Aurora pede a sua chave.

Para tirar: menu Iniciar, **Desinstalar a Aurora**.

## O que há neste repositório

Só o programa pronto para instalar, na página de [versões](https://github.com/Lucky-Level/aurora-releases/releases). O código-fonte da Aurora não é público. Os arquivos "Source code" que o GitHub põe em cada versão têm apenas este texto.

## Suporte

contato@falaaurora.com

## Direitos

© 2026 Fala Aurora. Todos os direitos reservados. O programa é para quem comprou uma chave. Não é permitido copiar, modificar, revender nem redistribuir.

A Aurora usa programas de terceiros, cada um com a sua licença. A lista completa vai dentro do programa instalado, no arquivo `LICENCAS.txt`.
