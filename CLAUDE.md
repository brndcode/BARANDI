# Home Rentals San Sebastián: reglas para responder a clientes

## Remitente: siempre telmo@homerentals.es o info@homerentals.es

Todo correo a clientes o propietarios sale **desde telmo@homerentals.es o desde info@homerentals.es**. Nunca desde un correo personal.

- Contesta desde la misma dirección en la que se recibió o se llevó la conversación: si el cliente escribió a info@, desde info@; si el hilo va con telmo@, desde telmo@.
- No escribas nunca el correo personal en correos, borradores, firmas ni documentos.
- Si la única cuenta conectada es la personal, **no envíes desde ella**: deja el correo preparado como borrador y avisa de que hay que enviarlo desde telmo@ o info@.

## REGLA DE ORO: el precio sube en verano

En **todos** los pisos, julio y agosto tienen tarifa de verano, más alta que la tarifa normal.

- Si la estancia incluye julio o agosto (aunque sea parcialmente), indica **siempre** el precio de verano junto al precio normal. No des nunca un único precio mensual para toda la estancia.
- Si no conoces la tarifa de verano de un piso, **no la inventes ni la omitas**: pregúntala antes de enviar la respuesta.

Tarifas de verano confirmadas en correos enviados:

| Piso | Tarifa normal | Julio y agosto |
|---|---|---|
| Boulevard 9 (Centro, Donostia) | 1.600 €/mes | 4.500 €/mes (suministros incluidos hasta 100 €/mes) |
| Duque de Mandas 40 (Egia, Donostia) | 1.200 €/mes | 2.500 €/mes |
| Iñigo de Loiola 13 (Lasarte-Oria) | 1.700 €/mes | 3.500 €/mes |
| Secundino Esnaola 40, 1.º C, "Grace" (Gros, Donostia) | 1.900 €/mes | 4.500 €/mes (suministros incluidos hasta 100 €/mes) |

## Suministros incluidos: siempre con tope de 100 €

Cuando los suministros van incluidos en el precio, lo están **hasta 100 € al mes**. Lo que pase de esa cantidad lo paga el inquilino.

- Nunca escribas solo "suministros incluidos": añade siempre "hasta 100 € al mes".

## Precios en la base de datos: son del propietario, no PVP

En Supabase, `pisos.tnormal` y `pisos.tverano` son la renta del **propietario**. El precio al cliente (PVP total) es más alto, porque incluye la comisión.

- A un cliente nunca le des los precios de `pisos`: usa el PVP (la tabla de arriba o los correos enviados).
- Si no conoces el PVP de un piso, pregúntalo antes de responder.
