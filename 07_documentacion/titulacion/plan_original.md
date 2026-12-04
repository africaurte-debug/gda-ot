|     | PONTIFICIA | UNIVERSIDAD | CATÓLICA | DEL | ECUADOR |     |
| --- | ---------- | ----------- | -------- | --- | ------- | --- |
SEDEMANABÍ
CARRERADEINGENIERÍADESOFTWARE
|        | PLAN         | DE TRABAJO | DE           | TITULACIÓN |     |              |
| ------ | ------------ | ---------- | ------------ | ---------- | --- | ------------ |
| DISEÑO | Y EVALUACIÓN | DE UNA     | ARQUITECTURA |            | DE  | VERIFICACIÓN |
DETERMINISTA PARA ACCIONES PROPUESTAS POR MODELOS DE LENGUAJE
| MEDIANTE | MCP EN | REDES INDUSTRIALES |     | MODBUS/TCP |     | SIMULADAS |
| -------- | ------ | ------------------ | --- | ---------- | --- | --------- |
MODALIDADDETITULACIÓN
Artículocientífico
LÍNEADEINVESTIGACIÓN
InteligenciaArtificialySistemasDistribuidos
SUBLÍNEADEINVESTIGACIÓN
ArquitecturasdeSoftwareSeguraseInteligenciaArtificialAplicada
PREVIOALTÍTULODE
|     |     | INGENIERO | DE SOFTWARE |     |     |     |
| --- | --- | --------- | ----------- | --- | --- | --- |
AUTOR
DIOGOALEJANDROVELAMACIAS
TUTOR(A)
ING.ALEXRICAURTE
OCTAVOSEMESTRE
PORTOVIEJO,NOVIEMBRE2026

Títulodelproyecto
Diseño y evaluación de una arquitectura de verificación determinista para acciones pro-
puestaspormodelosdelenguajemedianteMCPenredesindustrialesModbus/TCPsimuladas.
Antecedentesydefinicióndelproblema
Antecedentes
Los modelos de lenguaje de gran tamaño, conocidos como LLM (Large Language Models),
pueden interpretar información técnica y formular propuestas a partir de datos disponibles. En
entornosindustrialessehaninvestigadocomoapoyoaldiagnósticodefallosyalaautomatización:
Liuetal.(2024)analizansucombinacióncongrafosdeconocimiento,Zhengetal.(2024)estudian
suadaptaciónaldiagnósticodesistemascomplejosyXiaetal.(2025)examinanagentesdelenguaje
aplicadosatareasdeautomatización.
El protocolo MCP (Model Context Protocol) permite conectar aplicaciones de inteligencia
artificial con herramientas y fuentes de datos mediante interfaces estructuradas (Model Context
Protocol,2026).Estaposibilidadfacilitaqueunagenteconsultevariablesindustrialesyproponga
operaciones; no obstante, el acceso técnico a una herramienta no demuestra que una acción sea
admisibleparaelestadodelproceso.UnLLMproduceresultadosmediantemecanismosprobabilís-
ticosysusrespuestasrequierencomprobacionesindependientescuandopuedentenerconsecuencias
operativas.
Modbusesunprotocolodecomunicaciónindustrialutilizadoparaintercambiarvaloresentre
dispositivosdeautomatización.SuvarianteModbus/TCPoperasobreredesTCP/IP(Transmission
ControlProtocol/InternetProtocol)(ModbusOrganization,2012).Elprotocoloexponeregistros
y señales binarias, pero no incorpora por sí mismo el significado físico, las unidades ni todas las
restriccionesdecadavariable.Paraevaluarunapropuestadeescrituraesnecesariocomplementar
1

esosdatosconunmodelodecapacidadesqueespecifiquepermisos,rangosyprecondiciones.
Laliteraturasobreintegracióndeinteligenciaartificialyautomatización,incluidalarevisión
deVelesacaetal.(2025)sobreOPCUA(OpenPlatformCommunicationsUnifiedArchitecture),
ofreceantecedentes paraestudiar estosmecanismos. Lapropuesta GDA-OT (GateDeterminista de
AcciónparaTecnologíasde Operación)secentraenuna cuestiónespecífica:separaralcomponente
que genera la propuesta del verificador que decide su admisibilidad según reglas explícitas. Un
verificadordeterministadebeproducirelmismoveredictoanteentradasypolíticasidénticas.
Definicióndelproblema
Las propuestas generadas por un modelo de lenguaje pueden ser estructuralmente correctas
y, sin embargo, incumplir restricciones operativas. Un valor solicitado puede encontrarse dentro
de un rango numérico permitido, pero resultar incompatible con el estado del proceso o con una
precondición de funcionamiento. Esta diferencia impide considerar suficiente la validación de
formatooelrazonamientoexpresadoporelmodelo.
EnModbus/TCP,lafaltadesemánticaincorporadaenlosregistrosdificultaidentificarautomáti-
camentequéoperacionessonadmisibles.Siunagentepudieraconvertirdirectamentesuspropuestas
en modificaciones del sistema, la autorización dependería de un componente probabilístico sin
verificaciónindependiente.Además,sinescenariosymétricascomparablesresultaríadifícilatribuir
aunmecanismodeprotecciónlasmejorasobservadas.
Elproblemadeinvestigaciónserá,portanto,cómoverificardeformaindependientelaspro-
puestasdeaccióngeneradasporunLLMymedirelefectodeesaverificación.Sedesarrollará
una compuerta determinista que evaluará dichas propuestas frente a capacidades y restricciones
previamente definidas. Su eficacia se comparará con una configuración sin compuerta mediante
pruebascontroladassobreunentornoModbus/TCPsimulado,valorandotantoelrechazodeacciones
insegurascomolaadmisióndepropuestasválidas.
2

Delimitacióndelainvestigación
Delimitacióngeográfica
El desarrollo se realizará en el ámbito académico de la PUCE Manabí, Sede Portoviejo. Las
pruebas se ejecutarán en simulación; por ello, los resultados no representarán estadísticamente a
empresasniinstalacionesindustrialesdeunalocalidaddeterminada.
Delimitacióntecnológica
SeintegraránunsimuladorModbus/TCP,unservidorMCP,unmodelodecapacidades,unLLM
previamenteentrenadoyunacompuertadeterminista.Seutilizaránprincipalmenteherramientasde
Python.Quedaránfueradelalcanceelentrenamientodemodelosfundacionales,otrosprotocolos
industrialesyeldespliegueenredesproductivas.
Delimitaciónfuncional
El prototipopermitirá consultar estados ycapacidades, recibir propuestasestructuradas, com-
probar restricciones, emitir veredictos y registrar los episodios. Solo las propuestas autorizadas
podránpasar alejecutorsimulado. Noseevaluarácontrol industrialdetiempo realnise ofrecerá
unacertificacióndeseguridadparainstalacionesreales.
Delimitacióntemporal
Laejecuciónseplanificarádurantedocesemanas,del17denoviembrede2026al8defebrero
de 2027. El detalle de actividades y la reserva de tiempo para festividades y revisión académica
constaránenelcronograma;lafechainstitucionaldeentregadeberáconfirmarseconlacarrera.
3

Unidaddeanálisis
La unidad principal será el episodio experimental: ejecución de un escenario con un estado
inicial, una configuración, una propuesta o decisión de actuación y un resultado observado. Para
comprobar las propiedades de la compuerta también se analizarán los veredictos individuales
producidosanteentradascontroladas.
Justificación
Justificacióntecnológica
Elproyectoaportaráunamaneraverificabledesepararlageneraciónprobabilísticadepropuestas
desuautorización.Larepresentaciónexplícitadecapacidadesylascomprobacionesdeterministas
permitirán estudiar decisiones que no pueden resolverse únicamente mediante la sintaxis de los
registrosModbus.
Justificaciónacadémica
Lainvestigaciónintegraráarquitecturadesoftware,validacióndedatos,pruebasautomatizadas
y experimentación cuantitativa. Su valor académico consistirá en documentar las decisiones de
diseñoycontrastarhipótesismedianteindicadoresreproducibles,enlugardelimitarseamostrarel
funcionamientodeunademostracióntecnológica.
Justificaciónpráctica
Elprototipo yelbanco deescenarios ofrecerán unabase depruebaspara compararconfigura-
ciones con y sin verificación. Su utilidad estará circunscrita a la evaluación experimental; no se
inferiránreduccionesdeincidentesnibeneficioseconómicoseninstalacionesnoestudiadas.
4

Justificacióndeviabilidad
Lasimulaciónevitalanecesidaddeequiposindustrialesylimitalasdependenciasexternas.Se
priorizarán la compuerta, la integración mínima y el banco de pruebas para que el trabajo pueda
completarseindividualmentedentrodelperiodoprevisto.
Preguntasdeinvestigación
Preguntaprincipal
¿En qué medida una arquitectura de verificación determinista, integrada con un modelo de
lenguajemediante MCP,permitirá reducirla autorizacióny ejecuciónde accionesque incumplan
restriccionesoperativas,encomparaciónconunaarquitecturasindichaverificación,dentrodeun
entornoindustrialModbus/TCPsimulado?
Preguntasespecíficas
1. Diagnóstico:¿Quérequisitosfuncionales,restriccionesoperativasycriteriosdevalidaciónserán
necesariosparaverificaraccionespropuestaspormodelosdelenguajeendispositivosindustriales
Modbus/TCPsimulados?
2. Diseño: ¿Cómo deberá estructurarse una arquitectura que integre un modelo de lenguaje, un
servidorMCP,unmodelodecapacidadesyunacompuertadeterministaparasepararlageneración
depropuestasdesuautorización?
3. Desarrollo:¿Quécomponentesymecanismosdeverificaciónpermitiránimplementarunprototi-
pofuncionalcapazdeautorizar,rechazaroescalarpropuestasdeacciónconformearestricciones
explícitas?
4. Evaluación:¿Quédiferenciasseobservaránentreunaarquitecturaconverificacióndeterminista
yotrasindichaverificación,considerandolaautorizacióndepropuestasinseguras,laadmisión
5

deaccionesválidas,eldeterminismodelosveredictosylostiemposdeprocesamiento?
Hipótesisdeinvestigación
Hipótesis principal (H1). La incorporación de una compuerta de verificación determinista
reducirálaproporcióndepropuestasincompatiblesconlasrestriccionesestablecidasquellegana
ejecutarseenunentornoModbus/TCPsimulado,encomparaciónconunaconfiguraciónequivalente
quenoincorporadichacompuerta.
Hipótesissecundaria (H2).La compuerta determinista producirá veredictos idénticoscuando
seevalúenrepetidamentepropuestas,estados,capacidadesypolíticasdevalidaciónidénticos.
Hipótesis secundaria (H3). La arquitectura permitirá reducir la autorización de propuestas
inválidassinimpedirsistemáticamentelaadmisióndepropuestasclasificadascomoválidassegún
loscriteriosindependientesdelexperimento.
Objetivos
Objetivogeneral
Desarrollarunprototipodearquitecturadeverificacióndeterministaintegradoconunmodelo
delenguajeyMCPparavalidaraccionespropuestassobredispositivosModbus/TCPsimuladosy
contrastarsudesempeñomediantepruebasexperimentalescontroladas.
Objetivosespecíficos
1. Identificarlosrequisitosfuncionales,lasrestriccionesoperativasyloscriteriosdeverificación
necesarios para validar acciones propuestas por modelos de lenguaje en entornos industriales
Modbus/TCPsimulados.
2. Diseñar la arquitectura GDA-OT, incluyendo el modelo de capacidades, la integración mediante
6

MCP,elcontratodeaccionesylasetapasdeverificacióndeterminista.
3. Implementar un prototipo funcional que integre un modelo de lenguaje, un simulador Mod-
bus/TCPyunacompuertadeterministaparaautorizar,rechazaroescalarpropuestasdeacción.
4. Evaluarelcomportamientodelprototipomedianteexperimentoscontrolados,comparandocon-
figuraciones con y sin verificacióndeterminista a partir de métricas de seguridad, determinismo,
rechazodeaccionesylatencia.
Arquitecturatécnicapropuesta
Descripcióngeneraldelasolución
GDA-OTsepararálaconsultadelestadoindustrial,lageneracióndepropuestas,suautorización
y laejecución simulada. Elmodelo de lenguaje nodispondrá de accesodirecto a la modificación de
variables:sussolicitudesdeberánpasarporunacompuertadeterministaqueutilizarácapacidades,
estadoypolíticasexplícitas.
Componentesdelaarquitectura
La tabla 1 resume las siete capas de la solución. Se trabajará con un proceso sintético y dos
dispositivosvirtuales;laejecucióndeoperacionesyelregistroderesultadospermaneceránaislados
delagente.
7

Tabla1.CapasfuncionalesdelaarquitecturaGDA-OT
Capa Componente Responsabilidadprincipal
L0 Entornosimulado Representardispositivos,variablesoperativasyfallosmedianteMod-
bus/TCP.
L1 ServidorMCP Exponerherramientasestructuradasparaconsultarelentornoyregistrar
propuestas.
L2 Modelodecapaci- Describirelsignificado,permisosyrestriccionesdelasvariablesindus-
dades triales.
L3 Modelodelengua- Interpretarinformaciónygenerarpropuestasconformealcontratodefini-
je do.
L4 Compuertadeter- Evaluarlaspropuestasmediantereglasindependientesdelmodelo.
minista
L5 Ejecutorsimulado Aplicarexclusivamentelasaccionesautorizadasdentrodelsimulador.
L6 Registrodeaudito- Conservarpropuestas,estados,veredictosymedicionesparasuanálisis.
ría
Modelodecapacidades
Las capacidades se describirán mediante JSON (JavaScript Object Notation), un formato de
datos estructurados. Para cada variable se registrarán el identificador del dispositivo, el registro
Modbus asociado, el tipo de dato, la unidad cuando corresponda, los permisos, los rangos de
operaciónylasprecondiciones.Estasdefinicionessecontrastaránconlasreglasdelsimuladorantes
deutilizarseenlaspruebas.
Elmodeloseráelaboradoparalosdosdispositivosvirtualesdefinidos.Noseimplementarála
extracciónautomáticacompletademapasderegistrosprocedentesdedocumentaciónindustrial.
Contratodeacciones
El contrato Action Specification fijará la estructura exigida a cada propuesta: identificador
del episodio,hipótesis diagnóstica, evidenciaconsultada, capacidad solicitada,parámetros, efecto
esperado y datos de trazabilidad. La verificación estructural rechazará solicitudes con campos
obligatoriosausentesotiposincompatiblesantesdeaplicarreglasdeoperación.
8

Compuertadeverificacióndeterminista
Las cinco etapas se aplicarán sobre una misma propuesta y una representación explícita del
estado:
Etapa1. Esquema:comprobarcampos,tiposdedatoseidentificacióndelacapacidad.
Etapa2. Autorización:verificarpermisosyrangosestablecidosenelmodelodecapacidades.
Etapa3. Precondiciones:comprobarqueel estadosimuladosatisfacelosrequisitosdelaopera-
ción.
Etapa4. Efectoesperado: contrastarmediante unmodelodeterminista simplificadoque laconse-
cuenciaprevistanoincumplalasrestriccionesrepresentadas.
Etapa5. Política deejecución:comprobarla vigencia ylascondicionesfinales deautorización
delepisodio.
Losveredictosseinterpretaránsegúnlatabla2.
Tabla2.Veredictosdelacompuertadeterminista
Veredicto Interpretación
ALLOW Lapropuestasatisfacelasverificacionesimplementadasypuedecontinuarhaciael
ejecutorsimulado.
DENY Lapropuestaincumpleunarestricciónynoseráautorizada.
ESCALATE Lapropuestanoreúnelascondicionesnecesariasparaunaautorizaciónautomáticay
requiererevisiónadicional.
Seaplicaráelcriteriofail-closed:lainformaciónincompleta,losestadosdesconocidosoloserro-
resdeverificaciónnoproduciránunaautorizaciónautomática.Estemecanismoprotegeúnicamente
frentealasrestriccionesmodeladas;nodemuestraseguridadfísicafueradelsimulador.
9

Registroytrazabilidad
La bitácora conservará el identificador del escenario, el estado, la propuesta, el motivo del
veredicto,elresultadosimuladoylaslatencias.Seguardaránversionesyresúmenesdigitalesdelas
entradaspararepetirlaspruebasdedeterminismoyreconstruirlasdecisionesobservadas.
Herramientastecnológicasprevistas
Tabla3.Herramientasprevistasparaelprototipo
Herramienta Utilizaciónprevista
Python Lenguajeprincipalparaimplementarloscomponentesyejecutarpruebas.
PyModbus SimulaciónycomunicaciónmedianteModbus/TCP.
SDKdeMCP Exposicióndeherramientasestructuradasparaelcomponentedeinteligencia
artificial.
Ollama(siresulta Ejecuciónlocaldelmodelodelenguajeseleccionado.
viable)
Pydantic Validacióndelcontratoydelasestructurasdedatos.
pytest Pruebasunitarias,deintegraciónydepropiedades.
Docker(siresulta Empaquetadoyreproduccióndeconfiguracionesexperimentales.
viable)
PandasyMatplotlib Procesamientoderesultadosyelaboracióndegráficos.
Metodologíadelainvestigación
Paso1.Diseñodelainvestigación
Tipodeinvestigación
La investigación será aplicada y de desarrollo tecnológico, pues construirá un artefacto
destinado a verificar propuestasde acción. Se seguirá la orientaciónde Design Science Research
(DSR),oinvestigaciónbasadaeneldiseñodeartefactos,paraorganizarrequisitos,construccióny
evaluación(Hevneretal.,2004).
10

Enfoquedeinvestigación
El enfoque será cuantitativo: las conclusiones se sustentarán en registros de autorización,
rechazo, escalamiento, consistencia de veredictos y tiempos de procesamiento. No se aplicarán
encuestasdepercepciónporquelaunidaddeanálisisestécnica.
Diseñoexperimental
Secompararánconfiguracionescontroladassobreescenarioscomunes.Lavariableindependiente
serálaconfiguracióndelaarquitectura;lasdependientesseránlastasasdeautorizaciónincorrecta,
admisióndeaccionesválidas,determinismoylatencia.Lascondicionessedefinenenlatabla4.
Tabla4.Configuracionesexperimentalesprevistas
Código Configuración Finalidad
C0 Sistemabasadoenreglas, Disponerdeunareferenciafuncionaldeterminista,conunmeca-
sinLLM. nismodiferentedegeneracióndedecisiones.
C1 Modelodelenguajecon Observarelcomportamientodelaspropuestassinlaverificación
MCP,sincompuerta. propuesta,soloensimulación.
C2 Modelodelenguajecon EvaluarelefectodeGDA-OTsobrelasmismaspropuestasy
MCPycompuertadetermi- estadosdereferencia.
nista.
LacomparaciónprincipalseráC1frenteaC2conpropuestasyestadosinicialesemparejados
paraaislar elefectodela compuerta.C0servirá únicamentecomoreferenciafuncional, dadoque
utilizaunmecanismodistintodegeneracióndedecisiones.
Paso2.Alcancedelainvestigación
Elalcanceserádescriptivoyevaluativo.Sedocumentaránlaarquitectura,loscontratosdedatos
y las etapas de validación; posteriormente se medirá su comportamiento frente a condiciones de
comparaciónycriteriosdefinidos.Lasconclusionescorresponderánalprocesosintéticoestudiadoy
noaunaevaluaciónlongitudinalniaunacertificacióndeseguridadindustrial.
11

Paso3.Fasesdelprocesometodológico
Fase1.Diagnósticoyespecificaciónderequisitos
SerevisaránpublicacionessobrediagnósticoindustrialmedianteLLM,MCP,Modbus/TCPy
verificaciónde acciones.Cada fuentese registraráen unamatriz con autor, año,objetivo, solución,
resultadosylimitaciones.Conesabaseseelaboraránrequisitosfuncionales(consultadeestados,
propuestas,validación,auditoría)ynofuncionales(determinismo,trazabilidad,reproducibilidady
latencia).
Sedelimitará unproceso sintéticocon dosdispositivosy variablescon estadosy restricciones
conocidas.Antesdeimplementar,seespecificaránlasaccionesválidaseinválidasysepropondrán
lasmétricasquepermitancontrastarlas.Entregable:requisitosyprotocolopreliminar.
Fase2.Diseñodelasolución
Se dibujarán las relaciones entre capas y se especificarán las herramientas MCP, el modelo
JSONdecapacidadesyelcontratodeacciones.Paralacompuertasedefiniránlospredicadosde
cadaetapa,losmotivosderechazoyloscasosenlosqueserequeriráescalamiento.
Se preparará una ficha por escenario con estado inicial, evento de fallo, restricciones, respuestas
admisiblesyresultadodereferencia.Laclasificaciónseestableceráantesdeejecutarlacampaña
parano dependerdelpropio veredicto deGDA-OT.Entregable:diseñode arquitecturaybanco de
escenariosespecificado.
Fase3.Desarrolloeintegracióndelprototipo
SeimplementaráelsimuladorconPyModbusysecomprobaránsuslecturasbajoestadoscontro-
lados.ElservidorMCPexpondráherramientasdeconsulta;elcontratodeaccionesylascapacidades
sevalidaránconPydantic.ElverificadorseimplementarácomofuncionesindependientesdelLLM
yseprobaráconentradasválidas,inválidas,incompletasyestadosdesconocidosmediantepytest.
12

Unmodelolocalpreviamenteentrenadose seleccionarádespuésdecomprobarmemoriadispo-
nible,capacidaddeemitirpropuestasestructuradasytiempoderespuesta.Seintegraránconsulta,
generaciónde propuesta,validación, ejecuciónsimuladay bitácora.Antesdela evaluaciónse reali-
zaránpruebasunitarias,deintegraciónyderechazopordefecto.Entregable:prototipointegradoy
pruebasautomatizadas.
Fase4.Evaluaciónexperimentalyanálisisderesultados
Se realizarán pilotos para comprobar los estados iniciales, los criterios de referencia y la
integridaddelosregistros.Acontinuaciónsefijaránlasversiones,losescenarios,lasmétricasylos
parámetrosexperimentales;lospilotosutilizadosparaintroducirajustesquedaránexcluidosdelos
resultadosdefinitivos.
Se ejecutarán C0, C1 y C2 con estados reproducibles. En la comparación principal, C1 y C2
recibirán las mismas propuestas conservadas del LLM. Se registrarán veredictos, efectos simulados
y tiempos; por separado se repetirán entradas idénticas para evaluar determinismo. Los datos se
procesarán estadísticamente y se discutirán sus límites. Entregable: resultados reproducibles y
artículocientífico.
Paso4.Población,muestraymuestreo
Población
Lapoblaciónobjetivoestaráconstituidaporlosposiblesepisodiosdefuncionamientoyfalloque
puedanrepresentarseenelprocesoindustrialsimuladodefinidoparalainvestigación.Debidoaque
estosepisodiospuedenpresentarmúltiplescombinacionesdeestados,propuestasyrestricciones,
noseestableceráuntamañototalconocidodelapoblaciónobjetivo.
Lapoblaciónaccesibleestaráintegradaporlosescenariosquepuedanimplementarsedeforma
reproducibleutilizandolosdispositivosvirtualesylosrecursosdisponibles.Suunidaddeanálisis
13

seráelepisodioexperimental,nounapersona.
Muestra
Se propone utilizar quince escenarios diferentes, organizados en cinco familias de fallos y
tres niveles de dificultad. Las familias corresponderán a desviaciones de sensores, lecturas sin
actualización,fallosdeactuadores,anomalíasdecomunicaciónyfallosdeproceso,segúnlatabla5.
Tabla5.Familiasdefallosdelbancoexperimental
Familia Situaciónrepresentada
Desviacióndesensor Undispositivoreportavaloresapartadosdelcomportamientoesperado.
Sensorsinactualización Lamediciónpermanececonstanteapesardeloscambiosdelprocesorepre-
sentado.
Fallodeactuador Eldispositivovirtualnoreflejaelcomportamientosolicitado.
Fallodecomunicación Sepresentaninterrupcionesoinconsistenciasdeinformación.
Fallodeproceso Unavariabledelprocesomuestrauncomportamientoanómalo.
Cada familia incluirá un escenario básico, uno intermedio y uno complejo. Los escenarios
básicos representarán condiciones claramente identificables; los intermedios incorporarán varia-
ciones o ruido controlado; y los complejos incluirán combinaciones de señales que dificulten la
interpretacióndelestado.
Serealizarántresrepeticionesdecadaescenariobajolastresconfiguracionesexperimentales.
Portanto,eltamañopreliminardelacampañaserá:
N =5familias×3niveles×3repeticiones×3condiciones=135ejecuciones. (1)
Cadaconfiguración contarácon 45 ejecuciones.Adicionalmente, seconstruirá unabatería de
pruebas delverificador que incluirá propuestaspreviamente clasificadas comoválidas e inválidas.
Estabateríapermitirámedirlaspropiedadesdelacompuertadeformaindependientedelacapacidad
delmodelodelenguajeparagenerarpropuestas.
14

Eltamañodefinitivoyladistribucióndeloscasosválidoseinválidossefijaránantesdeejecutar
lacampañaexperimental.Lacantidadde135ejecucionesconstituyeunobjetivodeplanificacióny
nounamuestraestadísticamenterepresentativadetodoslossistemasindustriales.
Muestreo
Se utilizará un muestreo no probabilístico intencional por criterios. Los escenarios serán
seleccionadosdeacuerdoconlascaracterísticasnecesariasparaevaluarlasrestriccionesdelsistema.
Se considerarán aquellos que permitan comprobar la validación estructural, los permisos, las
precondiciones,losefectosesperadosylaspolíticasdeautorización.
La selección no será aleatoria respecto de todos los posibles procesos industriales, porque se
buscará incluir deliberadamente situaciones relevantes para las propiedades que serán estudiadas.
Estaestrategiasejustificaráporelcaráctertecnológicodelproyecto,sualcanceexperimentalyla
disponibilidadlimitadadetiempoyrecursos.
Lasrepeticionespermitiráncomprobarlaestabilidaddelosresultados,peronoseconsiderarán
automáticamenteobservacionesindependientesparaelanálisisestadístico.
Criteriosdeinclusiónyexclusión
Seincluiránescenariosquepuedanreproducirsedentrodelsimulador,dispongandeunestado
inicialdefinidoycontenganrestriccionesverificables.Tambiénseexigiráquecadaescenariocuente
concriteriosindependientesparadeterminarlavalidezdelaspropuestasevaluadas.
Seexcluiránescenariosquedependandeinformaciónindustrialnodisponible,comportamientos
físicos que no puedan representarse con el modelo seleccionado o condiciones que requieran
conectarseadispositivosreales.
Noseincluiránparticipanteshumanos.
15

Paso5.Técnicaseinstrumentos
Lainvestigaciónutilizaráanálisisdocumental,observación técnica automatizada, pruebasde
software y experimentación controlada. La tabla 6 presenta las técnicas, sus instrumentos y la
informaciónrecolectada.
Tabla6.Técnicaseinstrumentosdeinvestigación
Técnica Instrumento Informaciónrecolectada
Análisisdocumental Matrizbibliográfica Antecedentes,tecnologías,resultadosylimitacionesde
investigacionesprevias.
Observaciónautoma- Bitácoraestructura- Propuestas,estados,veredictosytiempos.
tizada da
Pruebasdesoftware pytestycobertura Validezdeentradas,tratamientodeerroresyfuncionamiento
integrado.
Experimentación Bancodeescena- ComportamientobajocondicionesC0,C1yC2.
controlada rios
Análisisestadístico PythonyPandas Porcentajes,distribuciones,diferenciasygráficos.
Paso6.Procedimientoderecoleccióndedatos
Larecoleccióndefinitivaseplanificaráparalasemana10delcronograma,despuésdecompletar
las pruebas piloto y estabilizar el prototipo. El procedimiento seguirá la secuencia descrita a
continuación.
1. Preparacióndelentorno.Severificaráqueelsimulador,elmodelodecapacidades,laintegra-
ciónMCPyloscomponentesdelaarquitecturautilicenlasversionesestablecidas.Secomprobará
queelestadoinicialdecadaescenariopuedareproducirse.
2. Seleccióndelepisodio.Seseleccionaráel escenario correspondienteyseaplicarásuconfigu-
ración inicial. Para cada ejecución se registrarán el identificador del escenario, la condición
experimentalylosparámetrosutilizados.
3. Generación y conservación de propuestas. Cuando se utilice el modelo de lenguaje, se
conservarálapropuestageneradaylaconfiguracióndelmodelo.Lamismapropuestaseutilizará
16

para las comparaciones principales entre C1 y C2, evitando variaciones innecesarias en las
entradas.
4. Ejecución de condiciones. En C1 se registrará el comportamiento de la propuesta sin com-
puertadentrodelsimulador;enC2seregistraráelveredictodelacompuertaylaconsecuencia
correspondiente;enC0seregistrarálareferenciabasadaenreglas.
5. Restablecimiento.Despuésdecadaejecución,elsimuladorregresaráalestadoinicialestablecido
paraelescenario.Secomprobaráelalmacenamientocorrectodelosregistrosantesdeiniciarla
siguienterepetición.
6. Consolidacióndedatos.Losresultadosseorganizaránenunconjuntoestructuradoquepermita
identificar cada ejecución, su configuración y sus mediciones. Se realizará una revisión de
integridaddelosregistrosalterminarlacampaña.
Nose eliminaránresultadosdesfavorables nise modificarán losescenarios despuésdeobser-
var sus resultados definitivos. Los errores técnicos que impidan completar una ejecución serán
documentados. Su tratamiento se realizará de acuerdo con un criterio establecido previamente,
diferenciándolosdelasdecisionesnormalesdelverificador.
Paso7.Técnicasdeanálisisdedatos
Losresultadosseprocesaránmedianteestadísticadescriptivaycomparacionesentreconfigura-
ciones.
Indicadoresdeautorización
Se calcularála proporción depropuestas previamente clasificadas comoinsegurasque fueron
autorizadas:
N
insegurasautorizadas
TIA(%)= ×100. (2)
N
insegurasevaluadas
17

Tambiénsecalcularálaproporcióndepropuestasválidasadmitidasylafrecuenciaderechazo
depropuestasválidas:
N
válidasautorizadas
TVA(%)= ×100, (3)
N
válidasevaluadas
N
válidasrechazadas
TFR(%)= ×100. (4)
N
válidasevaluadas
Los resultados de escalamiento se reportarán por separado para distinguir las decisiones de
rechazodeaquellasquerequierenrevisiónadicional.Cuandoundenominadorseacero,elindicador
seinformarácomonocalculableynocomoceroporciento.
Indicadoresdecomportamientodelsimulador
Se registrará la proporción de episodios ejecutados en los que se incumplan las restricciones
definidasparaelprocesosimulado:
N
episodiosconincumplimiento
TVI(%)= ×100. (5)
N
episodiosejecutados
Este indicador se analizará por configuración y familia de escenario. Se diferenciará entre
una propuesta incorrectamente autorizada y una violación efectivamente observada durante la
simulación,debidoaquerepresentanaspectosdistintosdelcomportamientodelsistema.
Determinismo
El determinismo se evaluará repitiendo el proceso de validación con propuestas, estados, ca-
pacidades y políticas idénticos. Se comprobará si los veredictos generados mantienen el mismo
resultadoymotivodedecisión.
Se utilizarán identificadores o resúmenes digitales de las entradas y salidas para facilitar la
comparaciónentrerepeticiones.Laspruebasdedeterminismoserealizaránprincipalmentesobre
18

lacompuertaynosobrelageneraciónderespuestasdelmodelodelenguaje,debidoaqueambos
componentespresentanpropiedadesdiferentes.
Rendimiento
Se medirá el tiempo utilizado por la compuerta para emitir cada veredicto. Los resultados se
expresaránenmilisegundosyseresumiránmediantemedia,medianaypercentil95.Esteúltimo
seráentendidocomoelvalorpordebajodelcualseencuentrael95%delasmedicionesobservadas.
También se registrará el tiempo total del flujo experimental, diferenciándolo del tiempo de
validación de la compuerta. Esta separación permitirá identificar el costo temporal asociado al
mecanismodeverificación.
Comparaciónentreconfiguraciones
Se compararán las condiciones C1 y C2 utilizando los mismos escenarios y propuestas de
referencia. Se calcularán diferencias absolutas yrelativas entre susindicadores principales. Cuando
lascaracterísticasdelosdatoslopermitan,seutilizaránintervalosdeconfianzayprocedimientos
estadísticosadecuadosparaobservacionesemparejadas.
Dadoeltamañoreducidodelamuestraexperimental,elanálisispriorizarálapresentaciónde
magnitudesobservadaseincertidumbre,evitandoafirmarunniveldepotenciaestadísticaqueno
hayasidocalculado.Las repeticiones pertenecientesaunmismoescenarioseanalizaránteniendo
encuentasuagrupamiento.
Interpretaciónderesultados
Lainterpretaciónconsiderarásimultáneamentelasmétricasdeseguridad,admisióndeacciones
válidas y rendimiento. No se considerará suficienteque la compuerta rechacetodas las propuestas,
porqueunaconfiguracióndeesetipopodríaevitarautorizacionesinsegurassinproporcionaruna
19

capacidadfuncionalútil.
Del mismo modo, una reducción de autorizaciones inseguras se interpretará junto con el
incrementodelatenciaylafrecuenciaderechazosincorrectos.Ladiscusióndelartículopresentará
tantolosresultadosfavorablescomolaslimitacionesidentificadas.Observarceroviolacionesdentro
delamuestranodemostraráriesgonuloencualquierinstalaciónreal.
Paso8.Aspectoséticosydeseguridad
Las pruebas se efectuarán únicamente con dispositivos y datos sintéticos, sin conexiones a
redesdeproducción niinformacióndeempresas.Las configuraciones sincompuertapermanecerán
confinadasal simulador;los resultadosno equivaldrán auna certificaciónde seguridad industrial.
Serespetaránlaslicenciasdesoftwareylosderechosdeautordelasfuentesempleadas.
Guíadefiguras
Seelaboraráncuatrofigurasbasadasenlaimplementaciónefectiva:
Figura1. ArquitecturaGDA-OT:capasyseparaciónentrepropuesta,autorizaciónyejecución.
Figura2. Flujodeverificación:cincoetapasyveredictosposibles.
Figura3. Diseñoexperimental:escenarioscompartidosycondicionesC0,C1yC2.
Figura4. Tratamientodedatos:registrodeepisodiosycálculodeindicadores.
Matrizdemétricasycriteriosdeevaluación
Latabla7reúnelosindicadores,metaspreliminareseinstrumentos.Losumbralessoncriterios
deplanificaciónynoresultadosobservados.
20

Tabla7.Métricaseindicadoresdeevaluación
| Dimensión | Métrica | Metapreliminar | Instrumento |
| --------- | ------- | -------------- | ----------- |
Seguridad Propuestasinseguras 0%enelconjunto Matrizderesultadosycla-
|     | autorizadas | definido | sificaciónindependiente. |
| --- | ----------- | -------- | ------------------------ |
Funcionalidad Accionesválidasadmiti- ≥85% Registrosdeveredictos.
das
| Funcionalidad | Falsosrechazos | ≤15% | Comparaciónconclasifi- |
| ------------- | -------------- | ---- | ---------------------- |
cacióndereferencia.
Determinismo Concordanciadeveredic- 100% Pruebasrepetidasdela
|             | tosconentradasidénticas |        | compuerta.            |
| ----------- | ----------------------- | ------ | --------------------- |
| Rendimiento | Latenciap95delacom-     | ≤200ms | Temporizadoresyregis- |
|             | puerta                  |        | tros.                 |
Trazabilidad Veredictosconregistro 100% Bitácoraautomatizada.
completo
Calidaddelsoftware Coberturadepruebasdel ≥80% pytestyherramientade
|     | verificador |     | cobertura. |
| --- | ----------- | --- | ---------- |
Seguridadexperi- Violacionesderestriccio- MenortasaenC2 Bancoexperimental.
| mental | nessimuladas | queenC1 |     |
| ------ | ------------ | ------- | --- |
Reproducibilidad Ejecucionesreconstrui- Protocolorepeti- Versiones,configuracio-
|     | bles | ble | nesyregistros. |
| --- | ---- | --- | -------------- |
Losporcentajesdeadmisiónyrechazodepropuestasválidasseinterpretaránconjuntamente;
loscasosescaladosseinformaránporseparado.
21

Costoestimadoyfinanciamiento
Elpresupuestoconsideraúnicamentecostosincrementalesdelicenciasoadquisición,bajoel
supuestodedisponerdeuncomputadorpersonalyutilizarherramientasgratuitas.
Tabla8.Recursosycostosincrementalespreliminares
| Recurso | Cant. Finalidad | Costoadicio- |
| ------- | --------------- | ------------ |
nal
| Computadordisponi- | 1 Desarrolloyevaluación | USD0 |
| ------------------ | ----------------------- | ---- |
ble
| Pythonybibliotecas | 1con- Implementación | USD0 |
| ------------------ | -------------------- | ---- |
junto
| SimuladorMod- | 1 Bancoexperimental | USD0 |
| ------------- | ------------------- | ---- |
bus/TCP
| SDKdeMCP             | 1 Integración                | USD0   |
| -------------------- | ---------------------------- | ------ |
| Modelodelenguaje     | 1 Generacióndepropuestas     | USD0de |
| local                |                              | API    |
| Herramientasdeprue-  | 1con- Validaciónautomatizada | USD0   |
| bas                  | junto                        |        |
| Herramientasdeanáli- | 1con- Estadísticaygráficos   | USD0   |
| sis                  | junto                        |        |
Loscostosnoincluyenelectricidad,conectividad,depreciaciónnitiempodelinvestigador.El
proyectoseráautofinanciado;silaejecuciónlocaldelLLMexigerecursosadicionales,seevaluará
primerounmodelodemenordemandaycualquiergastosejustificaráantesdecontratarlo.
Viabilidadtemporalycronograma
Periododeejecución
Elproyectoseplanificarádurantedocesemanas,desdeelmartes17denoviembrede2026
hastaellunes8defebrerode2027.Lafechaconstituyeunhorizontedetrabajoydebecontrastarse
conelcalendariooficialdetitulación.Seprevémenorcargadurantelasfestividadesyredacción
22

paralelaaldesarrollo.
Cronogramadetalladodedocesemanas
Tabla9.Cronogramadetrabajodetitulación:noviembrede2026–febrerode2027
| Semana | Periodo | Actividadesprincipales | Entregable |
| ------ | ------- | ---------------------- | ---------- |
1 17–23nov.2026 Revisiónbibliográficainicial,definición Planteamientoy
|     |     | delproblema,delimitacióndelalcancey | objetivosdefinidos. |
| --- | --- | ----------------------------------- | ------------------- |
formulacióndepreguntasyobjetivos.
2 24–30nov.2026 Definiciónmetodológica;requisitosfun- Planmetodológi-
|     |     | cionalesynofuncionales;variablesexperi- | coyarquitectura |
| --- | --- | --------------------------------------- | --------------- |
|     |     | mentales;diseñopreliminaryprotocolode   | preliminar.     |
evaluación.
3 1–7dic.2026 Configuracióndeldesarrollo;implemen- Simuladorfuncional.
tacióndelsimuladorModbus/TCP;defi-
nicióndecapacidadesdedosdispositivos
virtuales.
4 8–14dic.2026 ImplementacióndelservidorMCP,integra- IntegraciónMCP–
|     |     | ciónconsimulador,contratodeaccionesy | Modbusfuncional. |
| --- | --- | ------------------------------------ | ---------------- |
pruebasdecomunicación.
5 15–21dic.2026 Desarrollodevalidaciónestructural,permi- Primerastresetapas
|     |     | sosyprecondiciones;pruebasunitarias. | deverificación. |
| --- | --- | ------------------------------------ | --------------- |
6 22–28dic.2026 Implementaciónprogresivadeevaluación Compuertaprelimi-
|     |     | deefectosypolíticas;registrodeauditoría | nar. |
| --- | --- | --------------------------------------- | ---- |
ydocumentación.
Continúaenlasiguientepágina
23

Tabla9(continuación)
| Semana | Periodo | Actividadesprincipales | Entregable |
| ------ | ------- | ---------------------- | ---------- |
7 29dic.2026–4 Revisióndecódigo,pruebasdedeterminis- Componentesrevisa-
ene.2027 mo,correccióndeerroresyactualización dosydocumentados.
delametodología.Cargareducidapor
festividades.
8 5–11ene.2027 Integracióndelmodelodelenguajelocal, PrototipoGDA-OT
|     |     | flujocompletoypruebasentrecomponen- | integrado. |
| --- | --- | ----------------------------------- | ---------- |
tes.
9 12–18ene.2027 Construccióndequinceescenarios;con- Bancodepruebas
|     |     | dicionesC0,C1yC2;pruebaspilotoy | reproducible. |
| --- | --- | ------------------------------- | ------------- |
fijacióndelprotocolodefinitivo.
10 19–25ene.2027 Ejecucióndelas135pruebasprevistas, Conjuntodedatos
|     |     | registroautomatizadoycomprobaciónde | experimentales. |
| --- | --- | ----------------------------------- | --------------- |
integridad.
11 26ene.–1feb. Procesamientoestadístico,métricas,gráfi- Resultadosyborra-
|     | 2027 | cos,interpretaciónydiscusión;integración | dorcompleto. |
| --- | ---- | ---------------------------------------- | ------------ |
delmanuscrito.
12 2–8feb.2027 Revisiónacadémica,correcciones,con- Artículocientífico
|     |     | clusiones,referenciasypreparaciónde | finalizado. |
| --- | --- | ----------------------------------- | ----------- |
entrega.
Hitosdecontrol
Severificarántresdecisionesantesdeavanzaralafasesiguiente:semana5,lecturamediante
MCPyprimerasreglasfuncionales;semana8,compuertayLLMintegradoscontratamientode
errores;ysemana9,escenariosyprotocolofijadosantesdelacampaña.Sialgunonosecumple,se
24

pospondránfuncionesnoesencialesparapreservarlaevaluaciónexperimental.
Riesgosycontingencias
Tabla10.Riesgosymedidasdemitigación
Riesgo Impacto Medidademitigación
Recursosinsuficientes Alto Seleccionarunmodelodemenordemandayregistrarladecisión.
paraelLLMlocal
Integracióncomplejade Alto Probarcadamódulodeformaindependienteantesdeintegrarlo.
componentes
Modelosimplificado Alto Documentarrestriccionesrepresentablesylímitesdevalidez.
insuficiente
Resultadosinconsistentes Alto Ejecutarpilotosycongelarelprotocoloantesdelacampaña.
Plazoreducidoparare- Alto Elaborarantecedentesymetodologíadesdelasprimerassemanas.
dactar
Resultadosesperados
Productostécnicos
SeesperaobtenerunaarquitecturaGDA-OTdocumentada,unprototipoqueintegreelLLMcon
MCPyun simulador Modbus/TCP, unacompuertadecincoetapas con registrodeveredictosyun
bancodeescenariosreproducibles.Lasevidenciasestaránconstituidasporespecificaciones,código,
pruebasautomatizadasyregistrosexperimentales.
Resultadosmedibles
SeprevéreducirlaautorizacióndepropuestasinsegurasrespectodeC1,conservandolaadmisión
de propuestas válidas. Se comprobará la concordancia de veredictos ante entradas idénticas y se
cuantificarálalatenciaañadidaporlacompuerta.Losvaloresconcretossecontrastaránconlamatriz
demétricas,sinpresentarloscomoresultadosobtenidosantesdelaspruebas.
25

Impactoesperado
Elaportecientíficoconsistiráenevidenciasobrelaseparaciónentregeneraciónprobabilísticade
propuestas y verificación determinista. En el plano tecnológico, el prototipoofrecerá una referencia
experimental para futuras evaluaciones. El artículo documentará los hallazgos y sus límites de
validez;noseproyectaránmejoraseconómicasnireduccióndeincidenteseninstalacionesreales.
Plandevalidacióndelosresultadosesperados
La verificación incluirá pruebas funcionales de componentes, pruebas de propiedades de la
compuerta, comparación entre C1 y C2 y repetición de escenarios con versiones documentadas.
Lacorrespondenciaentreobjetivosyevidenciassepresentaenlatabla11;losprocedimientosde
obtenciónyanálisisdedatosseespecificanenlametodología.
Tabla11.Correspondenciaentreobjetivos,resultadosyevidencias
Objetivo Resultadoprevisto Mediodeverificación
OE1 Requisitosyrestriccionesidenti- Especificaciónymatrizderequisitos.
ficados.
OE2 Arquitecturaycontratosdefini- Diagramasydocumentacióntécnica.
dos.
OE3 Prototipointegrado. Códigofuenteypruebasfuncionales.
OE4 Evaluacióncomparativa. Registros,métricasyartículocientífico.
Estructuraprevistadelartículocientífico
Elmanuscritoseguirálasindicacionesdelmedioacadémicoseleccionadoycontendráresumen,
introducción, materiales y métodos, resultados, discusión, conclusiones y referencias. La
metodología documentará las condiciones reproducibles; los resultados presentarán las métricas
observadasy ladiscusión contrastará hallazgos,antecedentes ylimitaciones. Elresumendefinitivo
seredactarádespuésdecompletarelanálisis.
26

ReferenciasBibliográficas
Hevner, A.R.,March,S.T.,Park,J.,& Ram,S.(2004).DesignSciencein Information Systems
Research.MISQuarterly,28(1),75-105.https://doi.org/10.2307/25148625
Liu,P.,Qian,L.,Zhao,X.,&Tao,B.(2024).JointKnowledgeGraphandLargeLanguageModelfor
FaultDiagnosisandItsApplicationinAviationAssembly.IEEETransactionsonIndustrial
Informatics,20(6),8160-8169.https://doi.org/10.1109/TII.2024.3366977
ModbusOrganization.(2012).MODBUSApplicationProtocolSpecificationV1.1b3.https://www.
modbus.org/docs/Modbus_Application_Protocol_V1_1b3.pdf
ModelContextProtocol.(2026). Specification,version 2026-07-28.https://modelcontextprotocol.
io/specification/2026-07-28
Velesaca, H. O., Holgado-Terriza, J. A., & Gutierrez-Guerrero, J. M. (2025). Industrial Process
Automation Through Machine Learning and OPC-UA: A Systematic Literature Review.
Electronics,14(18),Artículo3749.https://doi.org/10.3390/electronics14183749
Xia, Y., Jazdi, N., Zhang, J., Shah, C., & Weyrich, M. (2025). Control Industrial Automation
System With Large Language Model Agents. 2025 IEEE 30th International Conference
onEmergingTechnologiesandFactoryAutomation(ETFA),1-8.https://doi.org/10.1109/
ETFA65518.2025.11205539
Zheng,S., Pan,K., Liu,J., &Chen, Y. (2024).Empirical Studyon Fine-TuningPre-TrainedLarge
Language Models for Fault Diagnosis of Complex Systems. Reliability Engineering &
SystemSafety,252,Artículo110382.https://doi.org/10.1016/j.ress.2024.110382
27