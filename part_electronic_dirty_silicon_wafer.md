[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Dirty Silicon Wafer

![Dirty Silicon Wafer](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_part_electronic_dirty_silicon_wafer.png)

`novadyne:part_electronic_dirty_silicon_wafer`

A gravação deu certo. Uma segunda passagem pela Lithography, com água, limpa o wafer.

## Como obter

### Gravar circuito

![Gravar circuito: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/gravar_wafer.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Stacked Electronic Circuit](https://github.com/nicotfpn/Novadyne-MOD/wiki/stacked_electronic_circuit) |

**Resultados possíveis:** 1 × [Dirty Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_dirty_silicon_wafer) **ou** 1 × [Failed Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_failed_silicon_wafer).

A chance depende da Valve Tier (consulte o guia Valves na navegação). Sem valve equivale ao tier 1: 70% de sucesso. Tier 7: 95%. A saída precisa estar vazia. Não consome água neste estágio.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/LitografiaBlockEntity.java)

</details>

## Onde usar

- Limpar wafer com água, em [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).
- Limpar wafer com água encanada, em [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).

<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:part_electronic_dirty_silicon_wafer
```

</details>
