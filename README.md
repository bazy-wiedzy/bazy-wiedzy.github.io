# bazy-wiedzy.github.io

Bazy wiedzy w jednym miejscu: **https://bazy-wiedzy.github.io/**

| Baza | Strona | Repozytorium (źródło treści) |
| --- | --- | --- |
| Elektronika i Telekomunikacja | [/eit/](https://bazy-wiedzy.github.io/eit/) | [EiT](https://github.com/bazy-wiedzy/EiT) |
| Fizyka | [/fizyka/](https://bazy-wiedzy.github.io/fizyka/) | [Fizyka](https://github.com/bazy-wiedzy/Fizyka) |
| Elektryka | [/elektryka/](https://bazy-wiedzy.github.io/elektryka/) | [Elektryka](https://github.com/bazy-wiedzy/Elektryka) |
| FPGA | [/fpga/](https://bazy-wiedzy.github.io/fpga/) | [FPGA](https://github.com/bazy-wiedzy/FPGA) |
| Budowa domu | [/budowa-domu/](https://bazy-wiedzy.github.io/budowa-domu/) | [BudowaDomu](https://github.com/bazy-wiedzy/BudowaDomu) |

## Jak to działa

- Treść każdej bazy żyje w jej własnym repozytorium (MkDocs Material, `tools/build_site.py`).
- To repozytorium buduje wszystkie bazy i spis (`index.html`) razem
  (`zbuduj.sh`) i publikuje je jako jedną stronę GitHub Pages
  (`.github/workflows/pages.yml`, Settings → Pages → Source: „GitHub Actions”).
- Przebudowa startuje po pushu tutaj, po pushu w repozytorium bazy (`repository_dispatch`
  `baza-zmieniona`, wymaga sekretu `BAZY_WIEDZY_TOKEN` w repozytorium bazy), co noc i ręcznie
  (Actions → Deploy to GitHub Pages → Run workflow).
- Repozytoria baz nie publikują własnych stron GitHub Pages (Pages wyłączone), żeby ich adresy
  nie kolidowały z `/eit/`, `/fizyka/`, `/elektryka/`, `/fpga/`, `/budowa-domu/`.

Lokalnie:

```bash
pip install "mkdocs==1.6.1" "mkdocs-material==9.7.7"
mkdir -p zrodla && for r in EiT Fizyka Elektryka FPGA BudowaDomu; do git clone --depth 1 https://github.com/bazy-wiedzy/$r zrodla/$r; done
./zbuduj.sh && python3 -m http.server -d _site
```
