# Jugar online, paso a paso

Os conectáis con [Tailscale](https://tailscale.com/download/windows), una red privada y gratuita. No hay que tocar el router.

## Solo la primera vez

**Todos**

1. Instalad el juego. El instalador ofrece instalar Tailscale: decid que sí.
2. Abrid Tailscale, junto al reloj de Windows, y entrad con vuestra propia cuenta.
3. Cuando Windows pida permiso para el juego, pulsad **Sí**. Solo abre el puerto UDP 7777 y solo para Tailscale.

**Quien crea la partida**

4. Entra en [tus ordenadores de Tailscale](https://login.tailscale.com/admin/machines).
5. En tu ordenador, pulsa los tres puntos y **Share**. Manda un enlace a cada amigo.

**Los demás**

6. Abrid ese enlace y aceptad.

## Cada vez que juguéis

**Quien crea la partida**

1. Abre el juego desde el escritorio. En la ventana negra sale tu dirección, que empieza por 100. Pásala a los demás.
2. En **Opciones**, pon cuántos vais a ser, de 1 a 6.
3. Vuelve y pulsa **Crear partida**.

**Los demás**

4. Abrid el juego y pulsad **Unirse a un amigo**.
5. Escribid la dirección y pulsad **Entrar**.

La partida empieza sola cuando estáis todos. Si falta alguien, quien la creó pulsa Intro y empieza ya.

## Si algo falla

| Qué pasa | Qué hacer |
|---|---|
| No entráis | Mirad que Tailscale ponga «Connected» en los dos ordenadores y que el amigo haya aceptado el enlace |
| Sigue sin entrar | Quien crea la partida abre **Revisar la red del juego** en el menú Inicio y acepta el permiso |
| Se corta | Esperad. El juego intenta volver a entrar solo |
| No tenéis todos la misma versión | Instalad todos la última de [Versiones](../../../releases/latest) |
| Va lento | Opciones, **Calidad de los gráficos** |

## Invitar a alguien a esta página

Es privada: solo la ve y la descarga quien esté invitado. El dueño entra en [Settings, Collaborators](../../../settings/access), pulsa **Add people** y escribe el usuario de GitHub de su amigo. El amigo acepta la invitación que le llega por correo.

[Volver a la portada](../README.md)
