# 🎮 UnrealEngineTranslator (Beta)

O **UnrealEngineTranslator** é um sistema de tradução em tempo real para jogos desenvolvidos na Unreal Engine. Inspirado no funcionamento do *XUnity.AutoTranslator*, o projeto nasceu para acabar com a barreira do idioma e permitir que mais jogadores aproveitem grandes títulos em português.

[![Baixar Última Versão](https://shields.io📥_Baixar_UnrealEngineTranslator-Releases-2ea44f?style=for-the-badge)](https://github.com)

---

### 📋 O que você precisa para funcionar

Coloque os seguintes arquivos na **pasta principal do jogo**:

1. **[UE4SS (Releases Oficiais)](https://github.com):** Instale a versão compatível com o seu jogo (caso ainda não tenha).
2. **[`repak.exe` (Releases Oficiais)](https://github.com):** Baixe a versão para Windows (`repak_cli-x86_64-pc-windows-msvc.zip`), extraia o `repak.exe` e coloque na pasta principal do jogo.
3. **[`UE4-DDS-Tools` (Releases Oficiais)](https://github.com):** Baixe e coloque na pasta principal do jogo.
4. **[`SetupUnrealTranslator.exe`](https://github.com):** Baixe na aba **Releases** deste repositório e coloque na pasta principal do jogo.

---

### ⚙️ Como o sistema funciona

* **Mod Automático (`TradutorUE`):** Ao executar o `SetupUnrealTranslator.exe`, ele cria a pasta `AutoTranslator` e gera um mod chamado **`TradutorUE`**, onde suas traduções ficam salvas. Graças ao UE4SS, o mod continua funcionando mesmo depois de fechar o programa, desde que os textos já tenham sido traduzidos.
* **Textos de Plugins e da Engine (`EngineTranslator_Plugins.exe`):** Ferramenta opcional dentro de `AutoTranslator\` para traduzir textos gerados via código (C++) ou plugins diretamente no executável do jogo (`<Projeto>-Win64-Shipping.exe`). Cria backup automático (`.bak`) antes de qualquer alteração.

> 📖 *Para o tutorial completo de uso do `EngineTranslator_Plugins.exe`, acesse a aba **[Releases](https://github.com)**.*

---

### ⚠️ Aviso Importante

* **Apenas jogos offline / single-player:** Não utilize em jogos online com sistema *Anti-Cheat*, pois tanto o UE4SS quanto a modificação de arquivos podem resultar em banimento.
* **Aviso do Windows Defender:** Por ser um executável independente sem assinatura digital paga, o Windows pode exibir um alerta do *SmartScreen*. Clique em **"Mais informações"** > **"Executar assim mesmo"**.
