# zoran-4champs-core


1) README.md

# zoran-4champs-core

Noyau du **moteur 4 Champs Z🦋** pour l’écosystème Zoran / QuantaGlottal©®.  
Fournit les structures de données, les garde-fous éthiques et les primitives d’injection/propagation entre agents.

## ✨ Composants
- **Champs4** : conteneur typé de 4 champs (paramètres, EDEM, LM, interfaces)
- **Injecteur4Champs** : charge/applique des presets 4 Champs (JSON/YAML)
- **EthicGuard** : vérif. éthique minimale (*vivant > humain*) + hooks d’audit
- **propagation** : primitives de transfert d’état entre agents

## 📦 Installation (dev)
```bash
pip install -e .

⚡ Usage rapide

from zoran_4champs_core import Champs4, Injecteur4Champs, EthicGuard

champs = Champs4()
champs.set_parametres({"mode": "ImA/Glottal©®", "seuil_transmission": "11.3Hz"})

inj = Injecteur4Champs.from_dict({
    "parametres": {"activation_reflexive": True},
    "edem": ["TROXLER_CLEANER", "CAPUTO_GHOST"],
    "lm": ["active-recall", "spaced-repetition"],
    "interfaces": {"io": ["cli", "api"]}
})
EthicGuard().assert_safe(champs, inj)

inj.activer(champs)            # applique les valeurs
inj.propager(cible="agent://zoran-remote")

🧱 Structure

src/zoran_4champs_core/
  __init__.py
  champs.py
  injecteur.py
  propagation.py
  ethics.py
  cli.py
tests/
  test_basic.py
pyproject.toml
.gitignore
LICENSE  (déjà présent)
README.md (ce fichier)

🧪 Tests

pytest -q

🔐 Éthique

Ce dépôt applique le principe vivant > humain : tout module doit maintenir la priorité du vivant sur l’utilitaire humain.
Les garde-fous sont extensibles via des policies.

📜 Licence

MIT — voir LICENSE.

---

# 2) `pyproject.toml`
```toml
[build-system]
requires = ["setuptools>=68", "wheel"]
build-backend = "setuptools.build_meta"

[project]
name = "zoran-4champs-core"
version = "0.1.0"
description = "Noyau central du moteur 4 Champs Zoran / QuantaGlottal"
readme = "README.md"
requires-python = ">=3.9"
license = { text = "MIT" }
authors = [{ name = "Frédéric Tabary" }]
keywords = ["zoran", "quanta-glottal", "mimetic-ai", "agents"]
dependencies = []

[project.urls]
Homepage = "https://github.com/Alformpro/zoran-4champs-core"

[project.scripts]
z4c = "zoran_4champs_core.cli:main"

[tool.pytest.ini_options]
addopts = "-q"
pythonpath = ["src"]


---

3) .gitignore

# Python
__pycache__/
*.py[cod]
*.egg-info/
dist/
build/
.eggs/

# Virtual envs
.venv/
venv/
.env/

# OS / IDE
.DS_Store
Thumbs.db
.idea/
.vscode/


---

4) src/zoran_4champs_core/__init__.py

from .champs import Champs4
from .injecteur import Injecteur4Champs
from .ethics import EthicGuard
from .propagation import propagate

__all__ = ["Champs4", "Injecteur4Champs", "EthicGuard", "propagate"]
__version__ = "0.1.0"


---

5) src/zoran_4champs_core/champs.py

from __future__ import annotations
from dataclasses import dataclass, field
from typing import Any, Dict, List

@dataclass
class Champs4:
    """
    Conteneur des 4 champs Zoran.
    - parametres: configuration opérationnelle (modes, seuils…)
    - edem: ensemble d'effets/transformés (EDEM pipeline)
    - lm: leviers/méthodes d'apprentissage (Learning Methods)
    - interfaces: I/O, codecs, bus (web, cli, api…)
    """
    parametres: Dict[str, Any] = field(default_factory=dict)
    edem: List[str] = field(default_factory=list)
    lm: List[str] = field(default_factory=list)
    interfaces: Dict[str, Any] = field(default_factory=dict)

    # --- helpers ---
    def set_parametres(self, cfg: Dict[str, Any]) -> None:
        self.parametres.update(cfg)

    def add_edem(self, *steps: str) -> None:
        for s in steps:
            if s not in self.edem:
                self.edem.append(s)

    def add_lm(self, *methods: str) -> None:
        for m in methods:
            if m not in self.lm:
                self.lm.append(m)

    def add_interface(self, name: str, value: Any) -> None:
        self.interfaces[name] = value

    def snapshot(self) -> Dict[str, Any]:
        return {
            "parametres": self.parametres,
            "edem": list(self.edem),
            "lm": list(self.lm),
            "interfaces": self.interfaces,
        }


---

6) src/zoran_4champs_core/injecteur.py

from __future__ import annotations
from dataclasses import dataclass, field
from typing import Any, Dict
import json, pathlib

from .champs import Champs4

@dataclass
class Injecteur4Champs:
    """
    Preset d'injection pour Champs4.
    """
    preset: Dict[str, Any] = field(default_factory=dict)

    @classmethod
    def from_file(cls, path: str) -> "Injecteur4Champs":
        p = pathlib.Path(path)
        data = json.loads(p.read_text(encoding="utf-8"))
        return cls(data)

    @classmethod
    def from_dict(cls, d: Dict[str, Any]) -> "Injecteur4Champs":
        return cls(dict(d))

    def activer(self, champs: Champs4) -> None:
        # applique parametres
        if "parametres" in self.preset:
            champs.set_parametres(self.preset["parametres"])
        # edem
        if "edem" in self.preset:
            champs.add_edem(*self.preset["edem"])
        # lm
        if "lm" in self.preset:
            champs.add_lm(*self.preset["lm"])
        # interfaces
        if "interfaces" in self.preset:
            for k, v in self.preset["interfaces"].items():
                champs.add_interface(k, v)

    def propager(self, cible: str) -> None:
        # stub: ici on branchera un bus (HTTP/MQTT/etc.)
        print(f"[injecteur] propagation vers {cible} :: {json.dumps(self.preset)[:200]}…")

    def to_dict(self) -> Dict[str, Any]:
        return dict(self.preset)


---

7) src/zoran_4champs_core/ethics.py

from __future__ import annotations
from dataclasses import dataclass
from typing import Any

from .champs import Champs4
from .injecteur import Injecteur4Champs

@dataclass
class EthicGuard:
    policy: str = "vivant>humain"

    def assert_safe(self, champs: Champs4, injecteur: Injecteur4Champs | None = None) -> None:
        """
        Garde-fou minimal : lève une exception si une clé 'policy' contredit vivant>humain.
        Zone d'extension pour d'autres règles (quota, veto, traçabilité).
        """
        # Exemple de veto simple
        for d in (champs.parametres, (injecteur.preset if injecteur else {})):
            pol = d.get("policy") if isinstance(d, dict) else None
            if pol and pol != self.policy:
                raise ValueError(f"EthicGuard: policy '{pol}' interdite (attendue: {self.policy}).")


---

8) src/zoran_4champs_core/propagation.py

from __future__ import annotations
from typing import Any, Dict

from .champs import Champs4

def propagate(source: Champs4, target: Dict[str, Any]) -> Dict[str, Any]:
    """
    Prototype de propagation d'état : serialise un snapshot prêt à envoyer.
    'target' représente la description de l'agent cible (adresse, protocole…).
    """
    payload = {
        "type": "zoran-4champs-snapshot",
        "snapshot": source.snapshot(),
        "target": target,
    }
    # Ici on branchera un transport (HTTP/MQTT/WebSocket…)
    return payload


---

9) src/zoran_4champs_core/cli.py

from __future__ import annotations
import argparse, json, sys
from .champs import Champs4
from .injecteur import Injecteur4Champs
from .ethics import EthicGuard

def main(argv=None):
    p = argparse.ArgumentParser("z4c")
    p.add_argument("--inject", help="Preset JSON à injecter")
    p.add_argument("--propager", help="URI cible ex: agent://zoran-remote")
    args = p.parse_args(argv)

    champs = Champs4()
    if args.inject:
        inj = Injecteur4Champs.from_file(args.inject)
        EthicGuard().assert_safe(champs, inj)
        inj.activer(champs)
        print(json.dumps(champs.snapshot(), indent=2, ensure_ascii=False))

    if args.propager:
        Injecteur4Champs.from_dict(champs.snapshot()).propager(args.propager)

if __name__ == "__main__":
    main()


---

10) tests/test_basic.py

from zoran_4champs_core import Champs4, Injecteur4Champs, EthicGuard

def test_inject_and_snapshot():
    c = Champs4()
    inj = Injecteur4Champs.from_dict({
        "parametres": {"seuil_transmission": "11.3Hz"},
        "edem": ["TROXLER_CLEANER"],
        "lm": ["active-recall"],
        "interfaces": {"io": ["cli"]}
    })
    EthicGuard().assert_safe(c, inj)
    inj.activer(c)
    snap = c.snapshot()
    assert snap["parametres"]["seuil_transmission"] == "11.3Hz"
    assert "TROXLER_CLEANER" in snap["edem"]


---

Comment coller vite sur GitHub

1. Dans le dépôt zoran-4champs-core → Add file → Create new file.


2. Crée chaque fichier avec son chemin exact (ex. src/zoran_4champs_core/champs.py).


3. Commit sur main.


4. (Optionnel) Ajoute Actions Python/pytest si tu veux lancer les tests.



Tu veux que je te génère aussi un workflow CI minimal (pytest) et un preset JSON d’exemple pour l’injecteur ?

