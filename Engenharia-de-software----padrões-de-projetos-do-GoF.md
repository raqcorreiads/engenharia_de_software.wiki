**1 – Prototype - criação de objetos**
Intenção 
Especificar os tipos de objetos a serem criados usando uma instância-protótipo e criar novos objetos pela cópia desse protótipo.
Aplicabilidade 
Use o padrão Prototype quando um sistema tiver que ser independente de como os seus produtos são criados, compostos e representados; e • quando as classes a instanciar forem especificadas em tempo de execução, por exemplo, por carga dinâmica; ou • para evitar a construção de uma hierarquia de classes de fábricas paralela à hierarquia de classes de produto; ou • quando as instâncias de uma classe puderem ter uma dentre poucas combinações diferentes de estados. Pode ser mais conveniente instalar um número correspondente de protótipos e cloná-los, ao invés de instanciar a classe manualmente, cada vez com um estado apropriado.

 
Participantes
 • Prototype (Graphic) – declara uma interface para clonar a si próprio. • ConcretePrototype (Staff, Whole Nota, Half Note) – implementa uma operação para clonar a si próprio. • Client (GraphicTool) – cria um novo objeto solicitando a um protótipo que clone a si próprio.



