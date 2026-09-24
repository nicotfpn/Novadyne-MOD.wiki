[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Copper Layer

![Copper Layer](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_part_copper_layer.png)

`novadyne:part_copper_layer`

Camada de cobre para a montagem do circuito e o craft do Processor.

## Como obter

### Reciclar wafer com falha

![Reciclar wafer com falha: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/reciclar_wafer.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Failed Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_electronic_failed_silicon_wafer) |

**Resultados possíveis:** 1 × [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer) **ou** 1 × [Base Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_base_wafer).

**50% para cada resultado**, um item por ciclo. Retire o que estiver na saída antes de começar.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/MaceratorBlockEntity.java)

</details>

### Prensar cobre

![Prensar cobre: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/prensar_cobre.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | Barra de cobre |

**Resultado:** 1 × [Copper Layer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_copper_layer).

Conversão 1:1. A saída deve estar vazia ou conter o mesmo resultado com espaço.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/WaferPressBlockEntity.java)

</details>

## Onde usar

- Craft de [Energy Cable](https://github.com/nicotfpn/Novadyne-MOD/wiki/energy_cable).
- Craft de [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).
- Montar circuito eletrônico, em [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).

<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:part_copper_layer
```

</details>
