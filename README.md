<div align="center">

# Mushin · 無心

*El tiempo no se cuenta, se siente.*

![Mushin](https://mushin-project.vercel.app/og-image.png)

</div>

---

Mushin es un focus timer donde **un aura viva reemplaza al countdown**. Una forma orgánica que se contrae mientras te enfocas y se expande cuando descansas. Sin números. Sin estrés. Solo el ritmo de tu sesión.

[**Ir a la app web →**](https://mushin-project.vercel.app)

---

## Descargar la app desktop

| Plataforma | Tipo | Notas |
|---|---|---|
| **macOS · Apple Silicon** (M1 / M2 / M3 / M4) | `.dmg` | Para Macs modernos |
| **macOS · Intel** | `.dmg` | Para MacBooks 2020 e iMacs anteriores |
| **Windows** | `.msi` o `.exe` | Windows 10+ |
| **Linux** | `.AppImage` · `.deb` | Distribuciones recientes |

Los binarios están en [Releases](https://github.com/kurodaSensei/mushin-releases/releases). Cada release publica las cuatro plataformas en paralelo.

---

## Instalación

### macOS

1. Descarga el `.dmg` para tu chip
2. Doble click → arrastra `Mushin.app` a `Applications`
3. **Primera vez:** click derecho sobre `Mushin.app` → **Abrir** → confirmar el aviso

> El binario no está firmado con Apple Developer ID. Por eso macOS muestra el aviso de "desarrollador no identificado". Solo se hace una vez — después se abre normal.

### Windows

1. Descarga el `.msi` (recomendado) o `.exe`
2. Doble click → seguir el wizard

> Windows SmartScreen puede mostrar un aviso similar al de macOS. Click en **Más información → Ejecutar de todos modos**.

### Linux

**AppImage** (universal, no requiere instalación):
```bash
chmod +x Mushin_*.AppImage
./Mushin_*.AppImage
```

**Debian / Ubuntu**:
```bash
sudo dpkg -i mushin_*.deb
```

---

## Qué hace

- **Aura como timer**: animación orgánica que respira con tu sesión. Focus contrae, break expande.
- **Tres atmósferas**: Shiro (zen), Kurai (cósmico), Honō (energético). Cosméticos, lógica idéntica.
- **Audio ambiente**: lo-fi, lluvia o brown noise. Shuffle infinito + crossfade. O genera brown noise sin archivos.
- **Bloques flexibles**: focus + pause entre 5 y 90 min. Define tu flow.
- **View modes**: pantalla completa, medio, widget flotante (always-on-top sobre cualquier app).
- **Offline-first**: cero cuenta, cero cloud. Streak y history en localStorage. Exporta cuando quieras moverte de máquina.
- **Gamification sutil**: rachas diarias, milestones que desbloquean variaciones. Si rompes la racha, no hay castigo.

---

## Versionado

Sigue [SemVer](https://semver.org). Los releases se publican en este repo cuando hay binarios nuevos. El código fuente vive en un repo privado — si quieres usar, modificar o contribuir, [escríbeme](https://alfredoromero.dev).

---

<div align="center">

*Mente sin interferencia.*

[mushin-project.vercel.app](https://mushin-project.vercel.app) · [alfredoromero.dev](https://alfredoromero.dev)

</div>
