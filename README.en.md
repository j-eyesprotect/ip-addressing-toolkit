# IP Addressing Toolkit

Excel / LibreOffice Calc tools for IP address planning and VLSM subnetting.

## Contents

- **`Calculateur-VLSM.xlsx`** — given a list of networks and the number of machines on each, automatically computes the minimum required CIDR, decimal subnet mask, and wildcard mask, then sequentially allocates addressing from a base network (network address, first/last usable IP, broadcast). Networks can be entered in any order and are automatically sorted largest to smallest (standard VLSM allocation rule).
- **`Plan-adressage-IP.xlsx`** — a tracking table to document the actual addressing of a network topology (device, interface, IP, mask, role), with decimal mask and wildcard mask computed from the entered CIDR.
- **`Aide-memoire-CIDR.xlsx`** — a quick-reference table of mask/CIDR/wildcard/usable hosts, from `/24` to `/32`.

## Usage

Open the files in Excel or LibreOffice Calc. Blue cells are meant to be filled in; grey cells are calculated automatically via formulas (no macros, no scripts — everything is native Excel/Calc, so it stays fully portable).
