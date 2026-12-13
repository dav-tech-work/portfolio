<div align="center">

# 🛡️ Mi portfolio: una web que me tomo en serio

**Seguridad primero. Pruebas siempre. Todo medido por terceros.**

[![Observatory](https://img.shields.io/badge/Mozilla%20Observatory-A%2B%20(160%2F100)-brightgreen)](https://developer.mozilla.org/en-US/observatory/analyze?host=daniel-arribas-velazquez.dav-tech.work)
![SSL Labs](https://img.shields.io/badge/SSL%20Labs-A-brightgreen)
![Security Headers](https://img.shields.io/badge/securityheaders-A%2B-brightgreen)
![TLS](https://img.shields.io/badge/TLS-1.3%20only-blue)
![Node.js](https://img.shields.io/badge/node.js-20-green)
![Express](https://img.shields.io/badge/express-5-lightgrey)
![License](https://img.shields.io/badge/license-MIT-blue)

> «Si tu backend no protege, entonces no sirve. Este sí lo hace.»

### 🌐 [daniel-arribas-velazquez.dav-tech.work](https://daniel-arribas-velazquez.dav-tech.work)

</div>

---

## 👋 De qué va esto

Esta es la web con la que me presento. Podría haber sido una plantilla con mi nombre encima.
No lo es: la he escrito entera, la he roto varias veces y la he rehecho otras tantas, porque
quería que lo que enseño fuera también lo que sé hacer.

**Empecé en julio de 2025.** Solo ese primer mes salieron **75 commits**, y en agosto otros 47.
Después la dejé reposar, y a finales de 2026 volví a ella con un diseño nuevo, más pruebas y una
auditoría de seguridad hecha con herramientas ajenas. En total, **184 commits** en el repositorio
de producción.

Se sirve desde **mi propio servidor de casa**, no desde un hosting con un clic. Las imágenes las
construyo yo, las despliego yo, hago copia de la máquina antes de tocar nada y, si un despliegue
sale mal, vuelve solo a la versión anterior. Esa parte no se ve en la web, pero es la que más
horas me ha llevado.

> **Sobre este repositorio.** Es una copia pública de una versión anterior (agosto de 2025).
> La web en producción ha cambiado mucho desde entonces: tiene un diseño nuevo y más pruebas.
> Las notas de seguridad de más abajo describen la web que está en línea hoy.

---

## 📊 En cifras

Todo esto se puede comprobar en el código; no hay números redondeados a mi favor.

| Qué | Cuánto |
| --- | --- |
| Commits en el repositorio de producción | **184** (122 solo en los dos primeros meses) |
| Código en `src/` de esta copia | **más de 11 000 líneas** |
| Módulos de middleware | **17** (CSP, CSRF, SRI, límite inteligente de peticiones, detección de bots, saneado, validación…) |
| Pruebas automáticas (web actual) | **301** |
| Ficheros de test en esta copia | **26**, en cinco carpetas: unitarias, integración, seguridad, e2e y rendimiento |
| Flujos de CI en GitHub Actions | **5** |
| Scripts `npm` de mantenimiento y auditoría | **51** |
| Documentos técnicos en `docs/` | **22** |
| Idiomas | **3**: castellano, inglés y catalán |

---

## 🔍 Lo que han dicho los analizadores

No me fío de mis propias notas. Pasé la web por cinco herramientas externas el **13 de diciembre de 2026**:

| Herramienta | Resultado |
| --- | --- |
| **Mozilla HTTP Observatory** | **A+**, 160/100, 12 de 12 pruebas pasadas |
| **Security Headers** | **A+**, las seis cabeceras presentes |
| **Qualys SSL Labs** | **A** en las cuatro direcciones (IPv4 e IPv6) |
| **ImmuniWeb SSL** | **A**; cumple PCI DSS y GDPR |
| **Hardenize** | HTTPS, HSTS, CSP, SRI y cookies en verde |

Solo se admite **TLS 1.3**.

**Lo que no es perfecto, y por qué lo cuento:** ImmuniWeb marca en HIPAA un cifrado no conforme y
la falta de OCSP, y Hardenize avisa de TLS y DANE. Son cosas de la capa de Cloudflare o del correo,
no del código. Prefiero dejarlo escrito a que lo descubra otro.

---

## 🛡️ Seguridad por capas

La seguridad no se me ocurrió al final: está en el diseño desde el primer commit.

**Cabeceras del navegador**
- **Content Security Policy estricta**: `default-src 'none'`, un *nonce* nuevo en cada respuesta y `script-src-attr 'none'`.
- **Subresource Integrity** en los scripts y estilos que vienen de fuera.
- **HSTS con precarga**, `Referrer-Policy: no-referrer` y `Permissions-Policy`.
- **Aislamiento de origen**: `COOP`, `COEP` y `CORP`.
- **Helmet** como base.

**En el servidor**
- **Límite de peticiones** con varios niveles, incluido uno que se adapta al comportamiento (`intelligent-rate-limiter`).
- **Validación y saneado** de toda la entrada (`advanced-validator`, `sanitizer`).
- **Protección CSRF** moderna y **detección de bots**.
- **Sesiones y JWT** que no arrancan sin secretos propios de al menos 32 caracteres.
- **Privacidad**: middleware propio y página de privacidad.

**En el proceso**
- Un test de seguridad por cada medida importante.
- `npm audit` en cada push, y **0 vulnerabilidades en producción** (`--omit=dev`) en la web actual.
- Escaneo de secretos en el CI.

Los detalles están en [`docs/CSP_Policy.md`](docs/CSP_Policy.md) y [`docs/Middlewares_Seguridad.md`](docs/Middlewares_Seguridad.md).

---

## 🧪 Pruebas

Cinco familias de pruebas, con **mocha**, **chai** y **supertest**:

| Familia | Qué comprueba |
| --- | --- |
| `test/unit` | Funciones sueltas |
| `test/integration` | Rutas y servicios trabajando juntos |
| `test/security` | Cabeceras, CSP, límites, entradas maliciosas |
| `test/e2e` | Recorrido completo de la aplicación |
| `test/performance` | Respuesta bajo carga |

Mi norma: **cada cambio de seguridad lleva su prueba, y la prueba se escribe antes del arreglo.**
Así, cuando algo se rompe, salta solo.

---

## ⚙️ Integración continua

Cinco flujos en GitHub Actions, uno por cada cosa que quiero vigilar:

| Flujo | Para qué |
| --- | --- |
| 🧪 **Testing** | Pruebas de unidad, integración, seguridad y e2e |
| 🔒 **Security** | Análisis de seguridad, `npm audit` y escaneo de secretos; también se lanza cada día a las 03:00 UTC |
| 📝 **Code Quality** | Lint y formato |
| ⚡ **Performance** | Pruebas de rendimiento |
| 📊 **Monitoring** | Comprobaciones de salud |

---

## 🚀 Despliegue

- **Docker** para construir y **Kubernetes (k3s)** para ejecutar; los manifiestos están en `kubernetes/`.
- Las imágenes llevan **fecha y commit en la etiqueta**, así que sé siempre qué versión corre.
- **Copia de la máquina completa** antes de cada despliegue.
- **Vuelta atrás automática** si el nuevo contenedor no arranca bien.
- **Redis opcional** para sesiones y caché: si no está, la web funciona igual.

---

## 🧱 Qué hay dentro

- **Node.js 20, Express 5 y EJS.** Sin framework de frontend: lo que se ve en pantalla lo escribo yo.
- **Tres idiomas** con los textos en `data/idiomas/` (`es`, `en`, `cat`).
- **Páginas**: inicio, sobre mí, formación, proyectos, homelab, contacto, currículum y privacidad.
- **Formulario de contacto** con validación y límite de envíos ([`docs/Sistema_Contacto.md`](docs/Sistema_Contacto.md)).
- **SEO** cuidado: mapa del sitio, `robots` y metadatos ([`docs/SEO_y_Indexacion.md`](docs/SEO_y_Indexacion.md)).

### Estructura

```
app.mjs          arranque de la aplicación
src/
  config/        entorno y fábrica de Express
  middleware/    17 módulos de seguridad y rendimiento
  routes/        rutas públicas, protegidas y de métricas
  utils/         validación, servicios, idioma, logger
  checks/        comprobaciones automáticas de seguridad y CSP
views/           plantillas EJS
data/idiomas/    textos en es, en y cat
public/          estilos, scripts e imágenes
test/            unit, integration, security, e2e y performance
docker/          Dockerfile y compose
kubernetes/      manifiestos de despliegue
scripts/         auditorías, salud y utilidades
docs/            documentación técnica
```

---

## ▶️ Arrancarlo en local

```bash
git clone https://github.com/dav-tech-work/portfolio.git
cd portfolio
npm install

cp config.env.example config.env
# Edita SESSION_SECRET y JWT_SECRET (32 caracteres o más, nunca los de ejemplo)

npm run dev
# http://localhost:3000
```

Con Docker:

```bash
docker compose -f docker/docker-compose.yml up --build
```

Pruebas:

```bash
NODE_ENV=test EMAIL_ENABLED=false npm test
```

---

## 🧭 Cómo pienso lo que hago

- **Pruebo antes de creer.** Una hipótesis no vale hasta que la he probado por el camino real.
- **Mido con herramientas ajenas.** Mis propias notas no cuentan como prueba.
- **Escribo lo que no sale bien.** Un informe sin fallos no se lo cree nadie.
- **No toco producción sin red.** Copia primero, cambio después, comprobación al final.
- **Documento lo que arreglo.** Cada fallo resuelto deja una nota para no repetirlo.

---

## 📬 Contacto

¿Te interesa lo que ves, o has encontrado algo que se me ha escapado? Escríbeme desde la propia web:

**<https://daniel-arribas-velazquez.dav-tech.work>**

---

<div align="center">

Licencia MIT · Hecho con paciencia, café y demasiadas auditorías 🛠️

</div>
