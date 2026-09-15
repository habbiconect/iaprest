# 🚀 SETUP FINAL: GitHub Pages + Freenom Domain

Tu website está listo en: `C:\Users\Usuario\Desktop\iaprest-website`

## Paso 1: Crear Cuenta GitHub (5 minutos)

1. Ve a https://github.com/signup
2. Crea una cuenta con tu email: automifya@gmail.com
3. Elige username: `iaprest` o similar
4. Verifica email
5. **IMPORTANTE:** Guarda tu username

## Paso 2: Crear Repositorio en GitHub (2 minutos)

1. Ve a https://github.com/new
2. **Nombre:** `iaprest` (sin .tk)
3. **Descripción:** "Plataforma de análisis de ayudas sociales con IA"
4. **Privacidad:** Public (IMPORTANTE para GitHub Pages)
5. **NO** inicialices con README
6. Click en "Create repository"
7. Copia la URL del repositorio: https://github.com/tuusername/iaprest.git

## Paso 3: Configurar Git y Pushear Código (5 minutos)

Abre PowerShell o cmd en tu PC y ejecuta:

```
cd C:\Users\Usuario\Desktop\iaprest-website

# Añade remoto
git remote add origin https://github.com/tuusername/iaprest.git
git branch -M main
git push -u origin main
```

Te pedirá autenticación. Usa:
- Username: Tu username GitHub
- Password: Token Personal Access (crear en GitHub Settings → Developer settings → Personal access tokens)

## Paso 4: Habilitar GitHub Pages (2 minutos)

1. Ve a tu repositorio GitHub
2. Click en "Settings"
3. En el menú izquierdo, busca "Pages"
4. **Source:** Selecciona "Deploy from a branch"
5. **Branch:** main
6. **Folder:** / (root)
7. Click en "Save"
8. Espera 2-3 minutos
9. Tu sitio estará disponible en: https://tuusername.github.io/iaprest

## Paso 5: Registrar Dominio en Freenom (5 minutos)

1. Ve a https://www.freenom.com
2. Click en "Register a new domain"
3. Busca: `iaprest` (sin escribir .tk)
4. Selecciona `.tk` (es gratis)
5. Click en "Get it now!"
6. Completa el registro (datos personales)
7. Elige duración: 12 meses (gratis)
8. Completa el formulario y confirma
9. **IMPORTANTE:** Guarda los datos de tu cuenta Freenom

## Paso 6: Configurar Dominio Freenom → GitHub Pages (10 minutos)

1. Ve a https://freenom.com (inicia sesión)
2. Click en "My Domains"
3. Selecciona tu dominio `iaprest.tk`
4. Click en "Manage Domain"
5. Ve a la sección "Nameservers" o "Management Tools"
6. Busca "Custom Nameservers" u opción similar
7. **REEMPLAZA con estos nameservers de GitHub:**
   ```
   ns1.github.io
   ns2.github.io
   ns3.github.io
   ns4.github.io
   ```
8. O, si Freenom no soporta nameservers personalizados, usa "DNS Management":
   - Añade registro A:
     - Name: @
     - Type: A
     - Value: 185.199.108.153
     - TTL: 3600
   - Repite para:
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - Añade registro CNAME:
     - Name: www
     - Type: CNAME
     - Value: tuusername.github.io
     - TTL: 3600

9. Click en "Save Changes"

## Paso 7: Crear CNAME en Tu Repositorio (3 minutos)

1. En tu PC, en la carpeta `iaprest-website`, crea un archivo: `CNAME`
2. Contenido del archivo:
   ```
   iaprest.tk
   ```
3. Sin extensión, solo `CNAME`
4. Luego:
   ```
   git add CNAME
   git commit -m "Add custom domain CNAME"
   git push
   ```

## Paso 8: Verificar Setup (5 minutos)

1. Espera 5-10 minutos para propagación DNS
2. Ve a: https://iaprest.tk
3. Deberías ver tu website

## Verificar Certificado HTTPS

Después de 24 horas:
1. Ve a tu repositorio GitHub
2. Settings → Pages
3. Deberías ver "✓ Your site is published at https://iaprest.tk"
4. El certificado HTTPS se genera automáticamente

---

## 🎯 URLs Finales

- **Website:** https://iaprest.tk
- **GitHub:** https://github.com/tuusername/iaprest
- **GitHub Pages:** https://tuusername.github.io/iaprest (también funciona, redirige a iaprest.tk)

---

## 📝 Notas Importantes

- El dominio .tk es **GRATIS** por 12 meses
- GitHub Pages es **GRATIS** e **ILIMITADO**
- Después de 12 meses, necesitarás renovar el dominio .tk
- Para mayor estabilidad futura, te recomendamos un dominio .com o .es pagado

---

¿Necesitas ayuda? La configuración es sencilla pero requiere algunos pasos. Tómate tu tiempo. 🚀
