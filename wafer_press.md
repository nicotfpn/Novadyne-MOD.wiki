[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Wafer Press

![Wafer Press](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_wafer_press.png)

`novadyne:wafer_press`

## Operação

| Propriedade | Valor |
| --- | --- |
| Capacidade | 15.000 FE |
| Consumo | 30 FE/t |
| Duração | 100 ticks / 5 s |
| Energia por ciclo | 3.000 FE |

Tempos consideram 20 ticks por segundo. Recebe energia, mas não fornece energia a outros blocos. Se faltar energia durante o trabalho, o progresso volta a zero.

**Slots:** entrada, saída e valve. A valve ainda não aplica bônus nesta máquina.

## Como obter

### Wafer Press

![Grade ou processo para Wafer Press](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/wafer_press.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 5 | Barra de ferro |
| 1 | [Ceramic Powder](https://github.com/nicotfpn/Novadyne-MOD/wiki/ceramic_powder) |
| 2 | Pistão |
| 1 | [Macerator](https://github.com/nicotfpn/Novadyne-MOD/wiki/macerator) |

**Resultado:** 1 × [Wafer Press](https://github.com/nicotfpn/Novadyne-MOD/wiki/wafer_press).

<details>
<summary>Ver no código</summary>

[Receita JSON](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/resources/data/novadyne/recipe/wafer_press.json)

</details>

## Onde usar

- Craft de [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).

## O que dá para fazer

### Prensar silício

![Prensar silício: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/prensar_silicio.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Pure Silicon](https://github.com/nicotfpn/Novadyne-MOD/wiki/pure_silicon) |

**Resultado:** 1 × [Silicon Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_silicon_wafer).

Conversão 1:1. A saída deve estar vazia ou conter o mesmo resultado com espaço.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/WaferPressBlockEntity.java)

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

### Prensar cerâmica

![Prensar cerâmica: entradas e saídas](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/prensar_ceramica.png)

| Quantidade | Ingrediente |
| ---: | --- |
| 1 | [Ceramic Powder](https://github.com/nicotfpn/Novadyne-MOD/wiki/ceramic_powder) |

**Resultado:** 1 × [Base Wafer](https://github.com/nicotfpn/Novadyne-MOD/wiki/part_base_wafer).

Conversão 1:1. A saída deve estar vazia ou conter o mesmo resultado com espaço.

<details>
<summary>Ver no código</summary>

[Lógica da máquina](https://github.com/nicotfpn/Novadyne-MOD/blob/main/src/main/java/com/novadyne/common/blockentity/WaferPressBlockEntity.java)

</details>



<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:wafer_press
```

</details>
