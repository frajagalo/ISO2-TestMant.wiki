## Resumen del estado inicial.-
Como se indica en el enunciado de la práctica, los plugins Pmd y Findbugs escanean el código fuente en Java y localizan problemas potenciales en el mismo. Los informes indican una serie de recomendaciones y cambios a efectuar en el código.
Análisis de código del plugin Pmd: 
* Utilización de variables con un nombre demasiado corto, con los consiguientes problemas de legibilidad y mantenibilidad que esto puede acarrear.
* Parámetros que no son asignados a ningún valor, y que pueden ser declarados como “final”.
* Clases que no declaran un constructor.
* Constructores vacíos.
* Estructuras if sin la debida indentación.
* Encadenamiento de llamadas a métodos.
* Nombres de variables excesivamente largos.
* Bucles for sin llaves que pueden originar confusión.
* Creación de objetos no en su lugar debido del código.
* Clases con constructores privados que deberían ser declaradas como “final”.
* Clases abstractas con nombres inadecuados para una buena comprensión del código.
* Asignaciones a “null” que deberían evitarse.
* Constructores innecesarios que podría generar el compilador automáticamente por nosotros.
* Permitir bucles for sin paréntesis que podrían ser motivo de ambigüedad.
* Clases que no declaran ningún constructor.

<h2><a name="PMD_Results"></a>Resultados del Informe PMD</h2>
<p>The following document contains the results of <a class="externalLink" href="http://pmd.sourceforge.net/">PMD</a> 5.6.1.</p></div>
<div class="section">
<h2><a name="Files"></a>Files</h2>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasLanzadora.java"></a>edu/uclm/esi/iso2/banco20193capas/Lanzadora.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>All methods are static.  Consider using a utility class instead. Alternatively, you could add a private constructor or make the class abstract to silence this warning.</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/Lanzadora.java#L10">10</a>&#x2013;<a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/Lanzadora.java#L30">30</a></td></tr>
<tr class="a">
<td>Parameter 'args' is not assigned and could be declared final</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/Lanzadora.java#L12">12</a></td></tr>
<tr class="b">
<td>Local variable 'pepe' could be declared final</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/Lanzadora.java#L16">16</a></td></tr>
<tr class="a">
<td>Local variable 'cuenta' could be declared final</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/Lanzadora.java#L19">19</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasdaoMovimientoCuentaDAO.java"></a>edu/uclm/esi/iso2/banco20193capas/dao/MovimientoCuentaDAO.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/dao/MovimientoCuentaDAO.java#L10">10</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasdaoMovimientoTarjetaCreditoDAO.java"></a>edu/uclm/esi/iso2/banco20193capas/dao/MovimientoTarjetaCreditoDAO.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/dao/MovimientoTarjetaCreditoDAO.java#L10">10</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsClienteNoAutorizadoException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoAutorizadoException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td># Use explicit scoping instead of the default package private level </td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoAutorizadoException.java#L4">4</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoAutorizadoException.java#L5">5</a></td></tr>
<tr class="a">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoAutorizadoException.java#L5">5</a></td></tr>
<tr class="b">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoAutorizadoException.java#L5">5</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsClienteNoEncontradoException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoEncontradoException.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="https://github.com/frajagalo/ISO2-TestMant/blob/mantenimiento/src/main/java/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoEncontradoException.java#L4">4</a></td></tr>
<tr class="a">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/ClienteNoEncontradoException.html#L5">5</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsCuentaInvalidaException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaInvalidaException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaInvalidaException.html#L4">4</a></td></tr>
<tr class="b">
<td>Parameter 'numero' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaInvalidaException.html#L5">5</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsCuentaSinTitularesException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaSinTitularesException.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaSinTitularesException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsCuentaYaCreadaException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaYaCreadaException.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/CuentaYaCreadaException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsImporteInvalidoException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/ImporteInvalidoException.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/ImporteInvalidoException.html#L4">4</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/ImporteInvalidoException.html#L5">5</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsLoginException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/LoginException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/LoginException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsPinInvalidoException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/PinInvalidoException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/PinInvalidoException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsSaldoInsuficienteException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/SaldoInsuficienteException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/SaldoInsuficienteException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsTarjetaBloqueadaException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/TarjetaBloqueadaException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/TarjetaBloqueadaException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasexceptionsTokenInvalidoException.java"></a>edu/uclm/esi/iso2/banco20193capas/exceptions/TokenInvalidoException.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Each class should declare at least one constructor</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/TokenInvalidoException.html#L3">3</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/TokenInvalidoException.html#L6">6</a></td></tr>
<tr class="b">
<td>Use explicit scoping instead of the default package private level</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/exceptions/TokenInvalidoException.html#L4">4</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelCliente.java"></a>edu/uclm/esi/iso2/banco20193capas/model/Cliente.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L12">12</a></td></tr>
<tr class="a">
<td>Document empty constructor</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L20">20</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L21">21</a></td></tr>
<tr class="b">
<td>Parameter 'apellidos' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L29">29</a></td></tr>
<tr class="a">
<td>Parameter 'nombre' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L29">29</a></td></tr>
<tr class="b">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L29">29</a></td></tr>
<tr class="a">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L38">38</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L38">38</a></td></tr>
<tr class="a">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L44">44</a></td></tr>
<tr class="b">
<td>Parameter 'nombre' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L50">50</a></td></tr>
<tr class="a">
<td>Parameter 'apellidos' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L56">56</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cliente.html#L64">64</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelCompra.java"></a>edu/uclm/esi/iso2/banco20193capas/model/Compra.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Parameter 'token' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Compra.html#L8">8</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Compra.html#L8">8</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Compra.html#L17">17</a></td></tr>
<tr class="a">
<td>Parameter 'token' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Compra.html#L25">25</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelCuenta.java"></a>edu/uclm/esi/iso2/banco20193capas/model/Cuenta.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L28">28</a></td></tr>
<tr class="b">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L39">39</a></td></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L39">39</a></td></tr>
<tr class="b">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L44">44</a></td></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L44">44</a></td></tr>
<tr class="b">
<td>Parameter 'cliente' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L53">53</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L54">54</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L55">55</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L64">64</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L68">68</a></td></tr>
<tr class="b">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L68">68</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L69">69</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L70">70</a></td></tr>
<tr class="b">
<td>Local variable 'movimiento' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L71">71</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L72">72</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L81">81</a></td></tr>
<tr class="a">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L85">85</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L85">85</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L86">86</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L87">87</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L88">88</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L89">89</a></td></tr>
<tr class="a">
<td>Local variable 'movimiento' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L90">90</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L91">91</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L99">99</a></td></tr>
<tr class="b">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L99">99</a></td></tr>
<tr class="a">
<td>Local variable 'movimiento' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L100">100</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L101">101</a></td></tr>
<tr class="a">
<td>Avoid excessively long variable names like numeroCuentaDestino</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L114">114</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L114">114</a></td></tr>
<tr class="a">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L114">114</a></td></tr>
<tr class="b">
<td>Parameter 'numeroCuentaDestino' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L114">114</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L115">115</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L116">116</a></td></tr>
<tr class="b">
<td>Local variable 'comision' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L118">118</a></td></tr>
<tr class="a">
<td>Local variable 'destino' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L120">120</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L121">121</a></td></tr>
<tr class="a">
<td>Parameter 'numero' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L124">124</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L125">125</a></td></tr>
<tr class="a">
<td>Local variable 'optCuenta' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L125">125</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L126">126</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L126">126</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L127">127</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L128">128</a></td></tr>
<tr class="a">
<td>Found 'UR'-anomaly for variable 'm' (lines '135'-'139').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L135">135</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L139">139</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L136">136</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L136">136</a></td></tr>
<tr class="b">
<td>Local variable 'mm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L136">136</a></td></tr>
<tr class="a">
<td>Avoid variables with short names like mm</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L136">136</a></td></tr>
<tr class="b">
<td>Found 'DD'-anomaly for variable 'saldo' (lines '137'-'139').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L137">137</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L139">139</a></td></tr>
<tr class="a">
<td>Local variable 'm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L138">138</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L138">138</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L139">139</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L148">148</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L149">149</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L151">151</a></td></tr>
<tr class="a">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L161">161</a></td></tr>
<tr class="b">
<td>Found 'UR'-anomaly for variable 'titular' (lines '161'-'168').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L161">161</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L168">168</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L162">162</a></td></tr>
<tr class="b">
<td>Local variable 'optCliente' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L162">162</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L163">163</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L163">163</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L164">164</a></td></tr>
<tr class="a">
<td>Local variable 'cliente' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L165">165</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L165">165</a></td></tr>
<tr class="a">
<td>Found 'DU'-anomaly for variable 'cliente' (lines '165'-'180').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L165">165</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L180">180</a></td></tr>
<tr class="b">
<td>Found 'DD'-anomaly for variable 'encontrado' (lines '166'-'169').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L166">166</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L169">169</a></td></tr>
<tr class="a">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L167">167</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L171">171</a></td></tr>
<tr class="b">
<td>Local variable 'titular' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L167">167</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L168">168</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L173">173</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L174">174</a></td></tr>
<tr class="a">
<td>Local variable 'tarjeta' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L175">175</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L178">178</a></td></tr>
<tr class="a">
<td>Parameter 'nif' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L190">190</a></td></tr>
<tr class="b">
<td>Found 'UR'-anomaly for variable 'titular' (lines '190'-'197').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L190">190</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L197">197</a></td></tr>
<tr class="a">
<td>Parameter 'credito' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L190">190</a></td></tr>
<tr class="b">
<td>Local variable 'optCliente' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L191">191</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L191">191</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L192">192</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L193">193</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L192">192</a></td></tr>
<tr class="b">
<td>Local variable 'cliente' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L194">194</a></td></tr>
<tr class="a">
<td>Found 'DU'-anomaly for variable 'cliente' (lines '194'-'209').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L194">194</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L209">209</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (object not created locally)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L194">194</a></td></tr>
<tr class="a">
<td>Found 'DD'-anomaly for variable 'encontrado' (lines '195'-'198').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L195">195</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L198">198</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L196">196</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L200">200</a></td></tr>
<tr class="a">
<td>Local variable 'titular' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L196">196</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L197">197</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L201">201</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L202">202</a></td></tr>
<tr class="b">
<td>Local variable 'tarjeta' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L203">203</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L207">207</a></td></tr>
<tr class="b">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L215">215</a></td></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L215">215</a></td></tr>
<tr class="b">
<td>Parameter 'titulares' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L223">223</a></td></tr>
<tr class="a">
<td>Parameter 'creada' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L231">231</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelManager.java"></a>edu/uclm/esi/iso2/banco20193capas/model/Manager.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>A class which only has private constructors should be final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L18">18</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L63">63</a></td></tr>
<tr class="b">
<td>Avoid excessively long variable names like movimientoTarjetaCreditoDAO</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L21">21</a></td></tr>
<tr class="a">
<td>Parameter 'movimientoDao' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L29">29</a></td></tr>
<tr class="b">
<td>Parameter 'cuentaDao' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L29">29</a></td></tr>
<tr class="a">
<td>Parameter 'tarjetaDebitoDAO' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L30">30</a></td></tr>
<tr class="b">
<td>Parameter 'clienteDAO' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L30">30</a></td></tr>
<tr class="a">
<td>Parameter 'movimientoTCDAO' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L30">30</a></td></tr>
<tr class="b">
<td>Parameter 'tarjetaCreditoDAO' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L31">31</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelMovimientoCuenta.java"></a>edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L16">16</a></td></tr>
<tr class="a">
<td>Document empty constructor</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L23">23</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L24">24</a></td></tr>
<tr class="b">
<td>Parameter 'cuenta' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L26">26</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L26">26</a></td></tr>
<tr class="b">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L26">26</a></td></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L36">36</a></td></tr>
<tr class="b">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L36">36</a></td></tr>
<tr class="a">
<td>Parameter 'cuenta' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L44">44</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L52">52</a></td></tr>
<tr class="a">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoCuenta.html#L60">60</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelMovimientoTarjetaCredito.java"></a>edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L16">16</a></td></tr>
<tr class="b">
<td>Document empty constructor</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L24">24</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L25">25</a></td></tr>
<tr class="a">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L27">27</a></td></tr>
<tr class="b">
<td>Parameter 'tarjeta' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L27">27</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L27">27</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L37">37</a></td></tr>
<tr class="a">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L37">37</a></td></tr>
<tr class="b">
<td>Parameter 'tarjeta' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L45">45</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L53">53</a></td></tr>
<tr class="b">
<td>Parameter 'concepto' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L61">61</a></td></tr>
<tr class="a">
<td>Parameter 'liquidado' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/MovimientoTarjetaCredito.html#L69">69</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelTarjeta.java"></a>edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Abstract classes should be named AbstractXXX</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L27">27</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L141">141</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L29">29</a></td></tr>
<tr class="a">
<td>Local variable 'dado' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L47">47</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L49">49</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L50">50</a></td></tr>
<tr class="a">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L53">53</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L54">54</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L55">55</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L58">58</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L59">59</a></td></tr>
<tr class="b">
<td>Avoid using Literals in Conditional Statements</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L58">58</a></td></tr>
<tr class="a">
<td>Parameter 'token' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L74">74</a></td></tr>
<tr class="b">
<td>Assigning an Object to null is a code smell.  Consider refactoring.</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L76">76</a></td></tr>
<tr class="a">
<td>Parameter 'id' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L88">88</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like id</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L88">88</a></td></tr>
<tr class="a">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L96">96</a></td></tr>
<tr class="b">
<td>Parameter 'titular' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L104">104</a></td></tr>
<tr class="a">
<td>Parameter 'cuenta' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L112">112</a></td></tr>
<tr class="b">
<td>Parameter 'activa' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Tarjeta.html#L124">124</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelTarjetaCredito.java"></a>edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.java</h3>
<table border="0" class="bodyTable">
<tr class="a">
<th>Violation</th>
<th>Line</th></tr>
<tr class="b">
<td>Avoid unnecessary constructors - the compiler will generate these for you</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L17">17</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L19">19</a></td></tr>
<tr class="a">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L31">31</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L31">31</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L34">34</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L35">35</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L36">36</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L37">37</a></td></tr>
<tr class="a">
<td>Local variable 'principal' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L38">38</a></td></tr>
<tr class="b">
<td>Local variable 'comision' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L39">39</a></td></tr>
<tr class="a">
<td>Local variable 'mComision' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L40">40</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L41">41</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L42">42</a></td></tr>
<tr class="b">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L56">56</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L56">56</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L59">59</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L60">60</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L61">61</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L62">62</a></td></tr>
<tr class="b">
<td>Local variable 'dado' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L63">63</a></td></tr>
<tr class="a">
<td>Found 'DU'-anomaly for variable 'dado' (lines '63'-'70').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L63">63</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L70">70</a></td></tr>
<tr class="b">
<td>Found 'DD'-anomaly for variable 'token' (lines '64'-'66').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L64">64</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L66">66</a></td></tr>
<tr class="a">
<td>Found 'DD'-anomaly for variable 'token' (lines '64'-'67').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L64">64</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L67">67</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L65">65</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L66">66</a></td></tr>
<tr class="a">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L82">82</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L82">82</a></td></tr>
<tr class="a">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L85">85</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L86">86</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L87">87</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L88">88</a></td></tr>
<tr class="a">
<td>Local variable 'principal' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L89">89</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L90">90</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L96">96</a></td></tr>
<tr class="b">
<td>Found 'UR'-anomaly for variable 'm' (lines '99'-'103').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L99">99</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L103">103</a></td></tr>
<tr class="a">
<td>Found 'DD'-anomaly for variable 'gastos' (lines '100'-'104').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L100">100</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L104">104</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like mm</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L101">101</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L101">101</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L101">101</a></td></tr>
<tr class="a">
<td>Local variable 'mm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L101">101</a></td></tr>
<tr class="b">
<td>Local variable 'm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L102">102</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L106">106</a></td></tr>
<tr class="b">
<td>Found 'UR'-anomaly for variable 'm' (lines '116'-'120').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L116">116</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L120">120</a></td></tr>
<tr class="a">
<td>Found 'DD'-anomaly for variable 'gastos' (lines '117'-'121').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L117">117</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L121">121</a></td></tr>
<tr class="b">
<td>Avoid variables with short names like mm</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L118">118</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L118">118</a></td></tr>
<tr class="b">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L118">118</a></td></tr>
<tr class="a">
<td>Local variable 'mm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L118">118</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L119">119</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L121">121</a></td></tr>
<tr class="a">
<td>Local variable 'm' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L119">119</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L120">120</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L121">121</a></td></tr>
<tr class="a">
<td>Parameter 'credito' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L125">125</a></td></tr>
<tr class="b">
<td>Parameter 'pinNuevo' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L130">130</a></td></tr>
<tr class="a">
<td>Parameter 'pinViejo' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L130">130</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L131">131</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L132">132</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaCredito.html#L134">134</a></td></tr></table></div>
<div class="section">
<h3><a name="eduuclmesiiso2banco20193capasmodelTarjetaDebito.java"></a>edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.java</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Violation</th>
<th>Line</th></tr>
<tr class="a">
<td>Each class should declare at least one constructor</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L13">13</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L83">83</a></td></tr>
<tr class="b">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L25">25</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L25">25</a></td></tr>
<tr class="b">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L42">42</a></td></tr>
<tr class="a">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L42">42</a></td></tr>
<tr class="b">
<td>Local variable 'dado' could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L45">45</a></td></tr>
<tr class="a">
<td>Found 'DU'-anomaly for variable 'dado' (lines '45'-'52').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L45">45</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L52">52</a></td></tr>
<tr class="b">
<td>Found 'DD'-anomaly for variable 'token' (lines '46'-'48').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L46">46</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L48">48</a></td></tr>
<tr class="a">
<td>Found 'DD'-anomaly for variable 'token' (lines '46'-'49').</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L46">46</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L49">49</a></td></tr>
<tr class="b">
<td>Avoid using for statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L47">47</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L48">48</a></td></tr>
<tr class="a">
<td>Parameter 'pin' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L64">64</a></td></tr>
<tr class="b">
<td>Parameter 'importe' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L64">64</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L73">73</a></td></tr>
<tr class="b">
<td>Parameter 'pinViejo' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L77">77</a></td></tr>
<tr class="a">
<td>Parameter 'pinNuevo' is not assigned and could be declared final</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L77">77</a></td></tr>
<tr class="b">
<td>Avoid using if statements without curly braces</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L78">78</a>&#x2013;<a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L79">79</a></td></tr>
<tr class="a">
<td>Potential violation of Law of Demeter (method chain calls)</td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/TarjetaDebito.html#L81">81</a></td></tr></table></div></div>
      </div>
    </div>
    <div class="clear">
      <hr/>
    </div>
    <div id="footer">
      <div class="xright">
              Copyright &#169;                   2020.
          All rights reserved.    
                  </div>
      <div class="clear">
        <hr/>
      </div>
    </div>
  </body>
</html>
