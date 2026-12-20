# App de Cierres (plantilla marca blanca para GoHighLevel)

App de celular para que los vendedores muevan clientes por etapas, agenden citas,
marquen "sí vino / no vino", registren apartados y ventas y agreguen notas.
Todo se guarda directo en la subcuenta de GoHighLevel del cliente.

- `index.html`: la app completa (sin datos de ningún cliente).
- `config.ejemplo.json`: formato de la configuración por cliente.
- Demo con datos ficticios: abrir `index.html?demo` (giros: `&giro=inmo`, `&giro=autos`, `&giro=clinica`).

## Instalar para un cliente nuevo (resumen)
1. Copiar esta carpeta a `clientes/<nombre-cliente>/`.
2. En la subcuenta GHL del cliente, crear una Integración privada "App Cierres" con permisos:
   contactos ver/editar, oportunidades ver/editar, calendarios ver, eventos de calendario ver/editar
   y usuarios ver (opcional, para separar por vendedor). La crea la persona del cliente o Soporte Digital;
   la llave nunca se pega en chats ni en este repositorio.
3. Abrir la app, poner el ID de la subcuenta y la llave, y llenar el asistente (marca, embudo, etapas,
   calendario, productos). Al final, "Descargar config.json" y subirlo a la carpeta del cliente
   junto con su `logo.png`. `config.json` NO lleva la llave.
4. Desde el menú ☰ > "Dar acceso a otro celular" se muestra un QR: cada vendedor lo escanea y entra solo.

La guía completa está en el Centro de descargas.
