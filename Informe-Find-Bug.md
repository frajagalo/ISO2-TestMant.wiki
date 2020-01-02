<h2><a name="FindBugs_Bug_Detector_Report"></a>FindBugs Bug Detector Report</h2>
<p>The following document contains the results of <a class="externalLink" href="http://findbugs.sourceforge.net">FindBugs</a></p>
<p>FindBugs Version is <i>3.0.1</i></p>
<p>Threshold is <i>medium</i></p>
<p>Effort is <i>min</i></p></div>
<div class="section">
<h2><a name="Summary"></a>Summary</h2>
<table border="0" class="bodyTable">
<tr class="a">
<th>Classes</th>
<th>Bugs</th>
<th>Errors</th>
<th>Missing Classes</th></tr>
<tr class="b">
<td>27</td>
<td>7</td>
<td>0</td>
<td>0</td></tr></table></div>
<div class="section">
<h2><a name="Files"></a>Files</h2>
<table border="0" class="bodyTable">
<tr class="a">
<th>Class</th>
<th>Bugs</th></tr>
<tr class="b">
<td><a href="#edu.uclm.esi.iso2.banco20193capas.model.Cuenta">edu.uclm.esi.iso2.banco20193capas.model.Cuenta</a></td>
<td>1</td></tr>
<tr class="a">
<td><a href="#edu.uclm.esi.iso2.banco20193capas.model.Manager">edu.uclm.esi.iso2.banco20193capas.model.Manager</a></td>
<td>6</td></tr></table></div><a name="edu.uclm.esi.iso2.banco20193capas.model.Cuenta"></a>
<div class="section">
<h3><a name="edu.uclm.esi.iso2.banco20193capas.model.Cuenta"></a>edu.uclm.esi.iso2.banco20193capas.model.Cuenta</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Bug</th>
<th>Category</th>
<th>Details</th>
<th>Line</th>
<th>Priority</th></tr>
<tr class="a">
<td>new edu.uclm.esi.iso2.banco20193capas.model.Cuenta(Integer) invokes inefficient new Long(long) constructor; use Long.valueOf(long) instead</td>
<td>PERFORMANCE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#DM_NUMBER_CTOR">DM_NUMBER_CTOR</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Cuenta.html#L45">45</a></td>
<td>Medium</td></tr></table></div><a name="edu.uclm.esi.iso2.banco20193capas.model.Manager"></a>
<div class="section">
<h3><a name="edu.uclm.esi.iso2.banco20193capas.model.Manager"></a>edu.uclm.esi.iso2.banco20193capas.model.Manager</h3>
<table border="0" class="bodyTable">
<tr class="b">
<th>Bug</th>
<th>Category</th>
<th>Details</th>
<th>Line</th>
<th>Priority</th></tr>
<tr class="a">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.clienteDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L34">34</a></td>
<td>Medium</td></tr>
<tr class="b">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.cuentaDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L32">32</a></td>
<td>Medium</td></tr>
<tr class="a">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.movimientoDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L33">33</a></td>
<td>Medium</td></tr>
<tr class="b">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.movimientoTarjetaCreditoDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L35">35</a></td>
<td>Medium</td></tr>
<tr class="a">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.tarjetaCreditoDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L37">37</a></td>
<td>Medium</td></tr>
<tr class="b">
<td>Write to static field edu.uclm.esi.iso2.banco20193capas.model.Manager.tarjetaDebitoDAO from instance method edu.uclm.esi.iso2.banco20193capas.model.Manager.loadDAO(CuentaDAO, MovimientoCuentaDAO, ClienteDAO, MovimientoTarjetaCreditoDAO, TarjetaDebitoDAO, TarjetaCreditoDAO)</td>
<td>STYLE</td>
<td><a class="externalLink" href="http://findbugs.sourceforge.net/bugDescriptions.html#ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD">ST_WRITE_TO_STATIC_FROM_INSTANCE_METHOD</a></td>
<td><a href="./xref/edu/uclm/esi/iso2/banco20193capas/model/Manager.html#L36">36</a></td>
<td>Medium</td></tr></table></div>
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
