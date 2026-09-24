[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Progressão industrial

1. **Prepare energia.** Construa o [Fuel Generator](https://github.com/nicotfpn/Novadyne-MOD/wiki/fuel_generator) para usar combustível de fornalha ou faça um [gerador solar](https://github.com/nicotfpn/Novadyne-MOD/wiki/basic_solar_generator). Coloque o gerador encostado na máquina. Para testes em criativo, use o comando do [guia de testes](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar).
2. **Faça o [Macerator](https://github.com/nicotfpn/Novadyne-MOD/wiki/macerator).** Processe argila para obter Ceramic Powder.
3. **Faça a [Wafer Press](https://github.com/nicotfpn/Novadyne-MOD/wiki/wafer_press).** O craft consome um Macerator; construa outro para manter as duas máquinas. A prensa transforma Ceramic Powder em Base Wafer, cobre em Copper Layer e Pure Silicon em Silicon Wafer.
4. **Faça o [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).** O craft consome uma Wafer Press. Construa outra para manter a produção dos componentes. Junte Silicon Wafer, Copper Layer e Base Wafer nos três slots, nessa ordem, para produzir Stacked Electronic Circuit.
5. **Faça a [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).** O craft consome um Processor e um circuito; conserve materiais para reconstruir a linha. Grave o circuito: sai Dirty Silicon Wafer ou Failed Silicon Wafer.
6. **Finalize ou recicle.** Limpe o wafer sujo com um balde de água ou com água do Water Sink transportada por cabos de fluido. Recicle o wafer com falha no Macerator: 50% Copper Layer, 50% Base Wafer.

Pure Silicon vem da fundição de quartzo. O wafer gravado é o final da cadeia implementada: ainda não tem aplicação posterior no mod.

## Fluxos de materiais

```mermaid
flowchart TD
    Q["Quartzo + calor"] --> S["Pure Silicon"]
    S --> W["Wafer Press: Silicon Wafer"]
    C["Cobre"] --> L["Wafer Press: Copper Layer"]
    A["Argila"] --> P["Macerator: Ceramic Powder"]
    P --> B["Wafer Press: Base Wafer"]
    W --> R["Processor: Stacked Electronic Circuit"]
    L --> R
    B --> R
    R --> E["Lithography: gravação"]
    E --> D["Dirty Silicon Wafer"]
    E --> F["Failed Silicon Wafer"]
    D --> T["Água + limpeza: Etched Silicon Wafer"]
    F --> X["Macerator: Copper Layer OU Base Wafer"]
```
