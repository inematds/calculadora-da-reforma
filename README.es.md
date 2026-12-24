# Calculadora abierta: comprueba si tu sistema calcula correctamente la CBS y el IBS

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

[![Calculadora abierta](guia/assets/banner-es.jpg)](https://inematds.github.io/calculadora-da-reforma/guia/es/)

## Qué es

Este kit explica y pone en marcha los tres programas que la Receita Federal publicó en GitHub en noviembre de 2026: la calculadora de la CBS, el IBS y el Impuesto Selectivo (empresas del régimen regular), la calculadora del Simples Nacional y el generador del PDF de la factura de servicios (DANFSe). Está dirigido a empresas, contadores, desarrolladores y personas curiosas. El kit incluye la **prueba del motor oficial**: la misma operación calculada en tu sistema y en el programa de la Receita, una al lado de la otra, con la diferencia señalada. Pídele a tu IA que lea el kit y te muestre el resultado. Si prefieres hacerlo manualmente, necesitas una computadora con Java 25. **No es un producto de la Receita**: es un kit de INEMA basado en su código abierto.

## 📖 Guía de uso

Guía completa (qué es, para quién, novedades de noviembre, cómo empezar): **https://inematds.github.io/calculadora-da-reforma/guia/es/**

<!-- VIDEO: entra o explicavideo do projeto quando publicado -->

## Pídeselo a tu IA

Abre Claude Code o Codex en una carpeta de tu computadora y pega esto:

```text
Lee el kit "calculadora-da-reforma" en https://github.com/inematds/calculadora-da-reforma (el README explica todo, incluida la instalación técnica).
Luego, en esta computadora:
1. Comprueba si el código de la Receita Federal es el original (script conferir-origem) y dime el resultado.
2. Revisa si tengo lo necesario (Java 25; Go solo para el PDF de la factura). Si falta algo, explícame qué falta y espera a que te diga que sí antes de descargar cualquier cosa.
3. Inicia la calculadora y ejecuta el ejemplo oficial. Muéstrame en español sencillo el impuesto de cada artículo y el motivo.
4. Dime cómo haría la misma prueba con las ventas de mi empresa.
No cambies nada en mi sistema ni en mis archivos. Muéstrame el plan y espera a que te diga que sí.
```

## Sin instalar: la calculadora en línea de la Receita

La Receita mantiene la misma calculadora en un sitio web, sin inicio de sesión: **[abrir la calculadora en línea](https://piloto-cbs.tributos.gov.br/servico/calculadora-consumo/calculadora)**. El 24/11/2026 el sitio ejecutaba la versión 1.7.2, la misma de GitHub. Lo que escribes allí va al sitio de la Receita, una venta por vez; la prueba del motor oficial con toda la planilla se ejecuta en tu computadora.

## Dónde descargar

La Receita no publica un instalador listo: las versiones en su GitHub traen solo el código, y `subir-calculadoras.sh` (o tu IA, con el pedido de arriba) descarga y arma el programa. Archivos: [kit en ZIP](https://github.com/inematds/calculadora-da-reforma/archive/refs/heads/main.zip) · <a href="https://github.com/ReceitaFederal"><img src="guia/assets/receita-github.jpg" width="28" alt="Receita Federal" align="absmiddle"></a> código oficial en **[github.com/ReceitaFederal](https://github.com/ReceitaFederal)** (el logo indica de dónde viene el código; este kit es del INEMA, no de la Receita).

## Qué hay aquí

| Archivo | Para qué sirve |
|---|---|
| [kit/PARA-QUEM.md](kit/PARA-QUEM.md) | Los 3 programas explicados y qué obtiene la persona, la empresa, el desarrollador y el contador |
| [kit/NOVIDADES.md](kit/NOVIDADES.md) | Qué cambió en noviembre de 2026 (tasa del 11,3% indicada por el TCU, versiones nuevas, notas técnicas), con fuentes |
| [kit/MEDICOES.md](kit/MEDICOES.md) | Lo que ejecutamos de verdad: cifras, tiempos, versiones y trampas |
| `kit/scripts/conferir-origem.sh` | Comprueba si el código en GitHub es el de la Portaria (commit de las versiones iniciales) |
| `kit/scripts/subir-calculadoras.sh` | Descarga, compila e inicia los 3 programas solo en tu computadora |
| `kit/scripts/teste_do_motor.py` | La prueba del motor oficial: tu sistema × el motor de la Receita, y escenarios de tasa |
| `kit/exemplos/` | Operación oficial, escenario con CBS del 11,3%, operación del Simples, valores de un "sistema" con errores, NFS-e ficticia y el PDF generado |

> **Atención.** El código de la Receita no tiene efecto de ley ni ofrece soporte al público (Portaria Cotec nº 342/2026, art. 6º). La responsabilidad por el impuesto sigue siendo de quien emite la factura. La licencia MIT permite usar el código, pero no el nombre ni los símbolos de la Receita para dar a entender que un producto es oficial. Este kit no es oficial.

## Cuánto cuesta

La guía, el kit y el código de la Receita son gratis. En el camino más fácil, usas Claude Code o Codex, que vienen con suscripción de pago: consulta el precio en el sitio oficial. Sin IA, tu área de TI ejecuta todo sin costo de programa. El kit no cobra por uso.

- **🧠 IA:** Lee el kit, revisa lo que falta en la computadora, ejecuta los programas y explica el resultado en español. Esto consume el límite de tu plan.
- **⚙️ Programa, sin IA:** Las calculadoras de la Receita, la prueba del motor oficial y el PDF de la factura se ejecutan en tu computadora, sin gastar IA.
- **🔌 Servicio externo:** Ninguna API de pago. El kit solo usa internet para verificar y descargar los programas, gratis. El cálculo se hace en tu computadora.

## Qué incluye el kit

Este kit te ayuda a comprobar si tu sistema calcula la CBS y el IBS igual que el programa abierto de la Receita, ítem por ítem, antes de emitir la factura. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Prueba del motor oficial](kit/scripts/teste_do_motor.py)**: compara la CBS y el IBS de tu sistema con los del programa de la Receita y señala los ítems con diferencia o error.
- **[Escenarios de alícuota de la CBS](kit/scripts/teste_do_motor.py)**: recalcula la misma operación con las alícuotas que elijas y muestra el total de CBS e IBS de cada una.
- **[Hoja de cálculo modelo de ventas](kit/exemplos/minhas-vendas.csv)**: recibe tus ventas, una línea por ítem, con los códigos fiscales, la base y el impuesto que calculó tu sistema.
- **[Instalador de las calculadoras](kit/scripts/subir-calculadoras.sh)**: descarga, compila y pone en funcionamiento los programas de la Receita en tu computadora. El del PDF de la factura solo se incluye si tienes Go.
- **[Verificación de origen](kit/scripts/conferir-origem.sh)**: comprueba si las versiones iniciales en el GitHub de la Receita son las mismas que están registradas en la resolución oficial.

**Lo que viene incluido**

- **[Ejemplo oficial con error a propósito](kit/exemplos/operacao-oficial.json)**: trae arroz, cerveza, escuela y carne con código equivocado, además de los valores de un sistema ficticio para comparar.
- **[Compra real de supermercado](kit/exemplos/resposta-supermercado-janeiro-cbs-11-3.json)**: muestra 121 líneas de una factura calculadas para enero de 2027, con CBS del 8,8% y del 11,3%.
- **[Ejemplo del Simples Nacional](kit/exemplos/operacao-simples.json)**: trae una venta de R$ 1.000 lista para calcular; la respuesta del programa de la Receita también viene en el kit.
- **[Factura de servicios ficticia y su PDF](kit/exemplos/danfse-exemplo.pdf)**: muestra el PDF que el generador de la Receita crea a partir de una factura de prueba, sin validez jurídica.
- **[Para quién sirve (en portugués)](kit/PARA-QUEM.md)**: explica los tres programas y lo que ganan la persona, la empresa, el desarrollador y el contador.
- **[Novedades de noviembre de 2026 (en portugués)](kit/NOVIDADES.md)**: reúne lo que cambió en la reforma y en los programas, con fecha y enlace de la fuente.
- **[Mediciones y trampas (en portugués)](kit/MEDICOES.md)**: registra las pruebas realizadas, con resultados, tiempos, versiones y los problemas encontrados en la instalación.

---

## Instalación técnica

### Requisitos previos

- `git`, `curl`, Python 3 (solo biblioteca estándar).
- **Java 25 o posterior** para las dos calculadoras (JDK 8, 17 o 21 no sirven). Sin instalarlo en el sistema: descarga el JDK 25 de [Adoptium](https://adoptium.net), descomprímelo y usa `JAVA_HOME=/caminho/jdk-25`.
- **Go 1.22+** solo para el generador de DANFSe (opcional).
- Internet la primera vez (Maven Wrapper descarga las dependencias). Después funciona sin internet (perfil `offline`).
- Probado en Linux arm64 (23/11/2026). Los repositorios oficiales también incluyen comandos para Windows.

### Paso a paso

```bash
git clone https://github.com/inematds/calculadora-da-reforma && cd calculadora-da-reforma

# 1. Comprobar el origen (compara las etiquetas iniciales con los commits de la Portaria)
bash kit/scripts/conferir-origem.sh

# 2. Descargar, compilar e iniciar los 3 programas en ./motores (solo en 127.0.0.1)
JAVA_HOME=/caminho/jdk-25 bash kit/scripts/subir-calculadoras.sh
#    puertos predeterminados 8080 (regular), 8082 (Simples), 8090 (DANFSe); para cambiarlos:
#    PORTA_REGULAR=18080 PORTA_SIMPLES=18082 PORTA_DANFSE=18090 bash kit/scripts/subir-calculadoras.sh

# 3. Calcular el ejemplo oficial (arroz, cerveza con IS, escuela, artículo con error)
python3 kit/scripts/teste_do_motor.py kit/exemplos/operacao-oficial.json

# 4. Prueba del motor oficial: comparar con lo que calculó TU sistema
python3 kit/scripts/teste_do_motor.py kit/exemplos/operacao-oficial.json --meu kit/exemplos/meu-sistema-exemplo.json

python3 kit/scripts/teste_do_motor.py kit/exemplos/minhas-vendas.csv --data 2027-03-10   # tu planilla (Excel → CSV, separador ;)

# 5. Escenarios de tasa de la CBS (8,8% del ejemplo oficial × 11,3% del TCU)
python3 kit/scripts/teste_do_motor.py kit/exemplos/operacao-oficial.json --cbs 8.8 11.3

# 6. Simples Nacional
curl -s -X POST http://127.0.0.1:8082/api/calculadora/observabilidade/simples-nacional \
  -H 'Content-Type: application/json' -d @kit/exemplos/operacao-simples.json

# 7. PDF de la NFS-e (DANFSe) a partir del XML
curl -s -X POST "http://127.0.0.1:8090/api/danfse" -H 'Content-Type: application/xml' \
  --data-binary @kit/exemplos/nfse-exemplo.xml -o danfse.pdf

# Apagar
kill $(cat motores/logs/*.pid)
```

Para usarlo con tus operaciones: prepara el JSON con el formato de `kit/exemplos/operacao-oficial.json` (Swagger en `http://127.0.0.1:8080/api/swagger-ui.html` muestra todos los campos) y el `meu.json` con los valores de `vCBS`/`vIBS` que calculó tu sistema para cada número de artículo. `teste_do_motor.py` devuelve el código 1 si algún artículo difiere en más de `--tolerancia` (predeterminado R$ 0,01) o tiene un error de entrada, así que sirve para pruebas automáticas (CI).

### Trampas que encontramos (y que el script ya evita)

1. El paso de la base de datos falla con `SQLITE_CANTOPEN` si no existe la carpeta `calculadora/db`: el README oficial no indica que haya que crearla.
2. Simples Nacional no tiene la carpeta `flyway/` (issue #5 abierta): usa la misma base de datos del régimen regular.
3. La respuesta con observabilidad es HTTP 200 aunque haya un artículo incorrecto: lee el `estadoItem` de cada artículo.
4. En 2027, `aliquotasNominais` es obligatorio y el resultado aparece como `CALCULO_SIMULADO` hasta que se registren las tasas oficiales.
5. En Simples, sin `pIBSSN`/`pCBSSN`, el artículo vuelve con VSN-004/VSN-006: la tasa efectiva proviene de PGDAS-D.
6. El SHA-512 de los zips de la Portaria no coincide con el zip generado por GitHub; comprueba el commit.

Detalles y cifras: [kit/MEDICOES.md](kit/MEDICOES.md).

## El proceso, de principio a fin

| # | Paso | Comando | Quién |
|---|---|---|---|
| 1 | Comprobar que el código es el publicado en la Portaria | `bash kit/scripts/conferir-origem.sh` | ⚙️ script |
| 2 | Descargar, compilar e iniciar los 3 motores | `bash kit/scripts/subir-calculadoras.sh` | ⚙️ script |
| 3 | Calcular el ejemplo oficial y leer la memoria de cálculo | `python3 kit/scripts/teste_do_motor.py kit/exemplos/operacao-oficial.json` | ⚙️ script |
| 4 | Preparar las operaciones más comunes de la empresa y lo que calculó tu sistema | `kit/exemplos/*.json` como modelo | 🧠 tú (o la IA, con tu autorización) |
| 5 | Prueba del motor oficial | `teste_do_motor.py OPERACAO.json --meu MEU.json` | ⚙️ script |
| 6 | Escenarios de tasa hasta que el Senado fije la CBS | `teste_do_motor.py OPERACAO.json --cbs 8.8 11.3` | ⚙️ script |
| 7 | Llevar las diferencias al proveedor/contador; repetir con cada versión nueva de la Receita | `git -C motores/<repo> pull` + pasos 2–5 | 🧠 tú |

## Fuentes

- [Portaria Cotec nº 342/2026 (DOU del 13/11/2026)](https://www.in.gov.br/web/dou/-/portaria-cotec-n-342-de-12-de-novembro-de-2026-744398356)
- [Receita Federal: anuncio de la publicación en GitHub](https://www.gov.br/receitafederal/pt-br/assuntos/noticias/2026/novembro/receita-federal-publica-primeiro-codigo-fonte-aberto-no-github-e-amplia-transparencia-da-reforma-tributaria)
- Repositorios: [régimen regular](https://github.com/ReceitaFederal/calculadora-rtc-regime-regular) · [Simples Nacional](https://github.com/ReceitaFederal/calculadora-rtc-simples-nacional) · [generador de DANFSe](https://github.com/ReceitaFederal/calculadora-rtc-gerador-danfse)
- Novedades de noviembre con fuentes: [kit/NOVIDADES.md](kit/NOVIDADES.md)

## Licencia

Kit (textos, scripts, ejemplos): MIT. El código de la Receita Federal se rige por la licencia MIT de sus repositorios y no está copiado aquí (el script lo descarga directamente de la fuente).

---

Gratis en [inema.club](https://inema.club), directamente en internet.
