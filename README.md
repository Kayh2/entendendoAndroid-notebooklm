# Entendo o Android: Entendendo a execução de apps

## Temas abordados: 
- arquitetura do sistema (camadas) 
- fluxo de build e instalação (APK/AAB)
- comportamento do runtime (Zygote, ART/Dalvik, dex, JIT/AOT, GC)
- ciclo de vida de componentes (Activity, Service, BroadcastReceiver, ContentProvider)
- gerenciamento de processos e memória (OOM, prioridades)
- mecanismos de IPC (Binder, intents, ContentProvider)
- segurança e permissões (sandbox, SELinux, assinaturas)
- comandos e ferramentas úteis (adb, logcat, dumpsys, systrace)

# Finalidade:  
Entender passo a passo como um app Android é iniciada e executada, diagnosticar problemas de performance e crashes usando ferramentas, entender isolamento e segurança entre apps, e aplicar esse conhecimento em depuração e otimização de aplicações.

# Fontes:
## Texto
- https://developer-android-com.translate.goog/topic/architecture/data-layer?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc
- https://medium.com/asos-techblog/android-clean-architecture-understanding-the-domain-layer-28bf81d83ef7
- https://developer-android-com.translate.goog/guide/app-bundle/app-bundle-format?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=pt&_x_tr_pto=tc
- https://www.android.com/intl/pt_br/articles/what-is-android/
- https://medium.com/@ravinnpawar/how-android-actually-works-an-insider-peek-into-the-os-you-thought-you-knew-4492bb314f18
- https://en.wikipedia.org/wiki/Android_(operating_system)

## Videos
- https://youtu.be/M6extgmQQNw?si=dgHufKbAgKW-WZg4
- https://youtu.be/5YxeAH34rpU?si=akI19ggb6avjQ3gA
- https://youtu.be/Thl_0ycg-i8?si=IuyWZK5oKPtpNyt1

# Top Perguntas
```js
  1. Quais são as causas mais comuns de queda de performance em cada camada e quais comandos/arquivos de log eu devo coletar e
  interpretar primeiro para identificar a raiz do problema?

  Resposta: 
  As quedas de performance na camada de aplicativos derivam majoritariamente de operações longas executadas na
  thread principal que bloqueiam a interface do usuário e de vazamentos de memória gerados quando o driver do Binder
  retém referências fortes de objetos, impedindo a coleta de lixo. No nível do framework e serviços de sistema, os gargalos
  surgem do congestionamento no processo system_server, que gerencia centenas de funções simultâneas, e da sobrecarga de comunicações
  interprocesso (IPC) realizadas via proxies e stubs do Binder. Já na camada de runtime (ART) e bibliotecas, pausas excessivas
  de Garbage Collection causam engasgos visuais, enquanto no Kernel Linux o problema reside em wakelocks que impedem o repouso do sistema.

--------------------------------------------------------------------------------------------
  2. O que fazer se um app pede uma permissão que eu não entendo — devo permitir ou não?

  Resposta:
  Se um aplicativo solicitar uma permissão que você não compreende ou que parece desnecessária para o funcionamento dele,
  a recomendação é não permitir inicialmente, uma vez que muitos apps pedem acesso a dados pessoais mesmo quando esses dados
  não são essenciais para sua finalidade. O sistema Android moderno utiliza um modelo de aceitação no qual você decide individualmente
  sobre cada permissão no momento em que ela é necessária, oferecendo total controle para gerenciar o que deseja compartilhar.

-----------------------------------------------------------------------------------------------------------------------------
  3. Como funciona o isolamento entre apps no Android e em que casos diferentes apps podem compartilhar o mesmo processo?

  Resposta:
  O isolamento entre apps no Android é realizado através de um mecanismo chamado sandbox, que mantém cada aplicativo
  em uma área isolada do sistema, impedindo o acesso a recursos alheios sem permissões explícitas.
  Esse isolamento é garantido tecnicamente pelo uso de memória virtual para separar fisicamente os espaços de endereçamento
  e pela execução de cada app em seu próprio processo Linux, que atua como uma unidade de proteção e contenção.
  
```
