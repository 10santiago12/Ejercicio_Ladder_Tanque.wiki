# 9. Conclusiones

* La tabla de verdad y las ecuaciones permitieron pasar directo al ladder: cada estado es una red y el error es una red con rama en paralelo.
* El HMI en CODESYS sirvió para probar todos los casos sin hardware, y el método de rectángulos acumulativos evitó meter más lógica al ladder.
* Pasar el programa de CODESYS a OpenPLC no fue copiar y pegar: hubo que cambiar nombres de variables, mapear pines y asignar direcciones.
* La mayor lección fue la del **pull-down**: algo que funciona en Arduino puede fallar con OpenPLC porque configura los pines distinto.
* El sistema detecta vacío, bajo, correcto y alto, y avisa cuando los sensores dan una combinación imposible, tanto en simulación como en hardware real.

---

⬅️ [[Problemas y soluciones|8-Problemas-y-Soluciones]] | ➡️ [[Referencias|10-Referencias]]
