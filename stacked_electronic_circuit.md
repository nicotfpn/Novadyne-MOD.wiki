[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Stacked Electronic Circuit

![Stacked Electronic Circuit](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_stacked_electronic_circuit.png)

`novadyne:stacked_electronic_circuit`

Circuito montado no Processor; pode ser gravado e é ingrediente da Lithography.

## Como obter

### Montar circuito eletrônico

![Montar circuito eletrônico: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/montar_circuito.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_silicon_wafer) |
| 1 | [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer) |
| 1 | [Base Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_base_wafer) |

**Resultado:** 1 × [Stacked Electronic Circuit](https://github.com/nicotfpn/Novadyne-MOD/wiki/stacked_electronic_circuit).

Coloque **Silicon Wafer, Copper Layer e Base Wafer nos três slots de entrada, da esquerda para a direita**. Consome 1 de cada.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/ProcessorBlockEntity.java)

</details>

## Onde usar

- Craft de [Advanced Solar Generator](https://github.com/nicotfpn/Novadyne-MOD/wiki/advanced_solar_generator).
- Craft de [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).
- Gravar circuito, em [Lithography](https://github.com/nicotfpn/Novadyne-MOD/wiki/litografia).

<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:stacked_electronic_circuit
```

</details>
