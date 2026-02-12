# Debian 13 GNOME డెస్క్‌టాప్ ఆపరెన్స్ సెటప్ ట్యూటోరియల్ (తెలుగు)

ఈ గైడ్ GNOME ఆపరెన్స్ మరియు ప్రవర్తనను మీకు కావాల్సినట్లుగా కాన్ఫిగర్ చేయడానికి. ఇది మీరు చేసిన admin setup + packages install లాగ్ ఆధారంగా ఉంది.

స్కోప్:
- టర్మినల్, పవర్, వాల్‌పేపర్ సెట్టింగ్స్ మార్చవద్దు.
- ఏదైనా setting/extension ఖచ్చితంగా అందుబాటులో లేకపోతే, సమీప సమానమైనదాన్ని వాడండి.

---

## లక్ష్య కాన్ఫిగరేషన్

### థీమ్ & విజువల్ స్టైల్
- GTK థీమ్: `Yaru-prussiangreen-dark`
- ఐకాన్ థీమ్: `Yaru-prussiangreen`
- కర్సర్ థీమ్: `Adwaita`
- Shell థీమ్: సెట్ చేయవద్దు (unset)

### ఫాంట్లు
- Interface Font: `Cantarell 11`
- Document Font: `Cantarell 11`
- Monospace Font: `Monospace 11`

### UI ప్రవర్తన
- Clock: Show Seconds → `false`
- Clock: Show Weekday → `false`
- Show Battery Percentage → `false`
- Enable Animations → `true`
- Locate Pointer Highlight → `false`

### విండో మేనేజ్‌మెంట్
- Button Layout: `appmenu:close`
- Focus Mode: `click`
- Shortcuts:
  - Switch Applications: `<Super>Tab`
  - Switch Applications backward: `<Shift><Super>Tab`
  - Switch Windows: `<Alt>Tab`
  - Switch Windows backward: `<Shift><Alt>Tab`
  - Close Window: `<Alt>F4`

### Taskbar / Dock / Panel
- Dash-to-Panel extension వాడాలి
- Panel: దిగువ (bottom)
- Enable చేయాల్సిన extensions:
  - `dash-to-panel@jderose9.github.com`
  - `apps-menu@gnome-shell-extensions.gcampax.github.com`
  - `drive-menu@gnome-shell-extensions.gcampax.github.com`
  - `ding@rastersoft.com`
  - Tiling Assistant (Debian లో ID భిన్నంగా ఉండొచ్చు)
  - AppIndicator support (Debian లో ID భిన్నంగా ఉండొచ్చు)

### File Manager (Nautilus)
- Default folder view: `list-view`
- Show hidden files: `false`

---

## 0) మీ లాగ్ ప్రకారం ఇప్పటికే చేసినవి
మీరు ఇప్పటికే:
- `sudo` ఇన్‌స్టాల్ చేసారు, మీ యూజర్‌ని `sudo` గ్రూప్‌లో add చేసారు.
- ఈ ప్యాకేజీలు/ఎక్స్టెన్షన్లు install చేసారు:
  - `gnome-tweaks`, `gnome-shell-extensions`, `gnome-shell-extension-manager`, `dconf-cli`
  - `gnome-shell-extension-dash-to-panel`
  - `gnome-shell-extension-apps-menu`
  - `gnome-shell-extension-drive-menu`
  - `gnome-shell-extension-desktop-icons-ng` (DING)
  - `gnome-shell-extension-appindicator`

ముఖ్య గమనిక:
- `gsettings` / `gnome-extensions` కమాండ్లు **root గా కాకుండా** మీ GNOME లో లాగిన్ అయిన **సాధారణ user** గా రన్ చేయాలి.
- root గా రన్ చేస్తే `gnome-extensions list` ఖాళీగా వస్తుంది, సెట్టింగ్స్ మీ యూజర్‌కు apply కావు.

---

## 1) మీరు root లో ఉన్నారా చెక్ చేయండి
root shell లో ఉంటే బయటకి రండి:
```bash
exit
```

మీరు ఎవరో చెక్:
```bash
whoami
# మీ username రావాలి (root కాదు)
```

## 2) GNOME సెట్టింగ్స్ అప్లై చేయండి (సాధారణ యూజర్‌గా, sudo లేకుండా)
ఈ commands ని మీ normal user terminal లో (GNOME session లో) రన్ చేయండి:

```bash
# Themes
gsettings set org.gnome.desktop.interface gtk-theme 'Yaru-prussiangreen-dark'
gsettings set org.gnome.desktop.interface icon-theme 'Yaru-prussiangreen'
gsettings set org.gnome.desktop.interface cursor-theme 'Adwaita'

# Fonts
gsettings set org.gnome.desktop.interface font-name 'Cantarell 11'
gsettings set org.gnome.desktop.interface document-font-name 'Cantarell 11'
gsettings set org.gnome.desktop.interface monospace-font-name 'Monospace 11'

# UI behavior
gsettings set org.gnome.desktop.interface clock-show-seconds false
gsettings set org.gnome.desktop.interface clock-show-weekday false
gsettings set org.gnome.desktop.interface show-battery-percentage false
gsettings set org.gnome.desktop.interface enable-animations true
gsettings set org.gnome.desktop.interface locate-pointer false

# Window management
gsettings set org.gnome.desktop.wm.preferences button-layout 'appmenu:close'
gsettings set org.gnome.desktop.wm.preferences focus-mode 'click'

# Keybindings
gsettings set org.gnome.desktop.wm.keybindings close "['<Alt>F4']"
gsettings set org.gnome.desktop.wm.keybindings switch-applications "['<Super>Tab']"
gsettings set org.gnome.desktop.wm.keybindings switch-applications-backward "['<Shift><Super>Tab']"
gsettings set org.gnome.desktop.wm.keybindings switch-windows "['<Alt>Tab']"
gsettings set org.gnome.desktop.wm.keybindings switch-windows-backward "['<Shift><Alt>Tab']"

# Nautilus (Files)
gsettings set org.gnome.nautilus.preferences default-folder-viewer 'list-view'
gsettings set org.gnome.nautilus.preferences show-hidden-files false
```

త్వరిత ధృవీకరణ:
```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.desktop.interface clock-show-seconds
gsettings get org.gnome.desktop.wm.preferences button-layout
gsettings get org.gnome.nautilus.preferences default-folder-viewer
```

## 3) Extensions enable చేయండి (సాధారణ యూజర్‌గా)
ముందు installed extensions list చూడండి:
```bash
gnome-extensions list
```

తర్వాత enable commands:
```bash
# Requested extensions
gnome-extensions enable dash-to-panel@jderose9.github.com
gnome-extensions enable apps-menu@gnome-shell-extensions.gcampax.github.com
gnome-extensions enable drive-menu@gnome-shell-extensions.gcampax.github.com
gnome-extensions enable ding@rastersoft.com

# AppIndicator support (Debian లో సాధారణంగా ఇది ఉంటుంది; రెండూ try చేయండి)
gnome-extensions enable appindicatorsupport@rgcjonas.gmail.com 2>/dev/null || true
gnome-extensions enable appindicator@ubuntu.com 2>/dev/null || true

# Tiling Assistant (ID భిన్నంగా ఉండొచ్చు; రెండూ try)
gnome-extensions enable tiling-assistant@leleat-on-github 2>/dev/null || true
gnome-extensions enable tiling-assistant@ubuntu.com 2>/dev/null || true
```

Enabled ఉందో చూడటానికి:
```bash
gnome-extensions info dash-to-panel@jderose9.github.com | sed -n '1,8p'
```

## 4) Dash-to-Panel ని bottom కి పెట్టండి
```bash
gsettings set org.gnome.shell.extensions.dash-to-panel panel-position 'BOTTOM'
```

## 5) GNOME Shell ని రీస్టార్ట్ / లాగ్ అవుట్
- **Wayland** (చాలా సందర్భాల్లో డిఫాల్ట్): Log out → Log in
- **Xorg**: `Alt`+`F2` → `r` → `Enter` (ఈ పద్ధతి Xorg లో మాత్రమే పనిచేస్తుంది)

## 6) థీమ్‌లు నిజంగా ఉన్నాయి లేదా fallback అవుతున్నాయా?
చెక్:
```bash
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
```

`Yaru-prussiangreen-dark` / `Yaru-prussiangreen` మీ సిస్టమ్‌లో ఇన్‌స్టాల్ అయి లేకపోతే GNOME ఇతర థీమ్‌కు fallback అవుతుంది.

థీమ్/ఐకాన్ ఫోల్డర్లు సాధారణంగా ఇక్కడ ఉంటాయి:
- GTK themes: `/usr/share/themes/` లేదా `~/.themes/`
- Icon themes: `/usr/share/icons/` లేదా `~/.icons/`

## 7) సమస్యలు వస్తే ఏమి పంపాలి?
ఈ outputs ని మీ normal user గా రన్ చేసి ఇక్కడ paste చేయండి:
```bash
gnome-shell --version
gnome-extensions list
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.interface icon-theme
gsettings get org.gnome.shell.extensions.dash-to-panel panel-position
```