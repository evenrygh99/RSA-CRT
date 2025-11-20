# RSA med CRT – Pedagogisk prosjekt

Dette prosjektet er strukturert for å støtte en rapport og demonstrasjon av RSA-algoritmen med optimalisering via Chinese Remainder Theorem (CRT).  
Alle matematiske deler refererer til seksjoner fra “Diskret Matematikk” kontekst.

## Innhold og kobling mot teori

| Seksjon | Teori | Fil(er) / Funksjoner |
|---------|-------|----------------------|
| 2.1 Kongruenser og kanselleringsbetingelser | Modulær aritmetikk, kansellering når gcd=1 | `number_theory/congruences.py` |
| 2.2 Euler's totient og teorem | φ(n), a^{φ(n)} ≡ 1 (mod n) | `number_theory/euler.py` |
| 2.3 Utvidet Euklids algoritme | gcd, Bézout-koeffisienter, invers | `number_theory/euclid.py` |
| 2.4 Chinese Remainder Theorem (CRT) | Løsning av systemer, RSA-optimalisering | `number_theory/crt.py`, `rsa/core.py` |
| RSA nøkkelgenerering | p, q, n, φ(n), e, d | `rsa/keys.py`, `rsa/primes.py` |
| RSA kryptering/dekryptering | M^e mod n, C^d mod n | `rsa/core.py` |
| CRT-optimalisering | dp, dq, q_inv, recombine | `rsa/core.py` |
| Ytelsestest | Standard vs CRT | `benchmarks/timing.py` |
| Små eksempler | p=5,q=11,e=3 | `examples/textbook.py` |
| Full demonstrasjon | End-til-end | `examples/demo_flow.py` |
| Tester | Enkle pytest tester | `tests/` |

## Kjøring

Installer avhengigheter (kun pytest nødvendig):
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Eksempler:
```bash
python examples/textbook.py
python examples/demo_flow.py
python benchmarks/timing.py
pytest
```

## Pedagogiske mål

- Vise tydelige matematiske steg i kode (docstrings + print i eksempler).
- Skille teori (number_theory) fra anvendelse (rsa).
- Sammenligne ytelse med og uten CRT.

## Sikkerhetsadvarsler

Dette er ikke produksjonsklar kryptografi:
- Ingen padding (OAEP/PKCS#1) ⇒ meldingen må være mindre enn n.
- Ingen sidekanalbeskyttelse.
- Pseudo-tilfeldighet via `random` (burde bruke `secrets` / `os.urandom`).
- Miller–Rabin uten ekstra deterministiske baser.

For seriøs bruk: se bibliotekene `pycryptodome` eller `cryptography`.

## Videre arbeid

- OAEP i `rsa/padding.py`.
- Mer robuste tester (property-based med `hypothesis`).
- Logging av mellomsteg (CRT).
- Konfigurerbart antall Miller–Rabin runder etter bitlengde.
- Jupyter Notebook med interaktiv teori.

## Lisens

Forslag: MIT.
