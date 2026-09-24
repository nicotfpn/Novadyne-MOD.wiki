[Início](https://github.com/nicotfpn/Novadyne-MOD/wiki/Home) · [Receitas](https://github.com/nicotfpn/Novadyne-MOD/wiki/receitas) · [Máquinas](https://github.com/nicotfpn/Novadyne-MOD/wiki/maquinas) · [Materiais](https://github.com/nicotfpn/Novadyne-MOD/wiki/materiais) · [Valves](https://github.com/nicotfpn/Novadyne-MOD/wiki/valves) · [Progressão](https://github.com/nicotfpn/Novadyne-MOD/wiki/progressao) · [Como testar](https://github.com/nicotfpn/Novadyne-MOD/wiki/testar)

---

# Silicon Wafer

![Silicon Wafer](https://raw.githubusercontent.com/nicotfpn/Novadyne-MOD/main/wiki/assets/generated/icon_part_silicon_wafer.png)

`novadyne:part_silicon_wafer`

Sai da Wafer Press e entra na montagem do circuito. Também é necessário para construir o Processor.

## Como obter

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

## Onde usar

- Craft de [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).
- Montar circuito eletrônico, em [Processor](https://github.com/nicotfpn/Novadyne-MOD/wiki/processor).

<details>
<summary>Pegar este item em criativo</summary>

```mcfunction
/give @s novadyne:part_silicon_wafer
```

</details>
