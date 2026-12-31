# Mudanças

As versões são as tags `ucrt64-vN`. O que foi testado em cada uma, e por quê,
está no [README](README.md#como-foi-testado).

## Não publicada

- A licença dos scripts deste repositório é a NIPS-CERN 1.1. Os pacotes do
  bundle continuam com as deles.

## ucrt64-v3 (2026-11-17)

- O GHDL 6.0.0 (`ghdl-mcode`), o simulador de VHDL da AURORA.
- Os pacotes pedidos ficam nas versões do `ucrt64-v2`. As dependências soltas
  têm revisões novas, e o `sqlite3` passou a se chamar `sqlite`.
- O smoke tem seis fluxos: entraram o GHDL e o cocotb com o GHDL.
- Os arquivos se chamam `aurora-msys-<tag>`, e não mais `lace-msys-<tag>`.

## ucrt64-v2 (2026-10-22)

- As mesmas versões de Icarus, Verilator, Perl, Python e cocotb, com revisões
  novas do gcc 16.2, do binutils, do mingw-w64, do expat, do sqlite e do
  `msys2-runtime`.
- O `packages.txt` pede a `libatomic`, que deixou de vir com o gcc e que todo
  modelo do Verilator usa.

## ucrt64-v1 (2026-10-05)

- A primeira versão: Icarus, Verilator, gcc 16.2, Perl, `make`, `sh` e o
  Python 3.14 com o cocotb 2.1.0, do UCRT64 do MSYS2.
