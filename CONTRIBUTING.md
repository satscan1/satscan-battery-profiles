# Contributing to the battery profiles

Thanks for helping to make the list complete. This page tells how a profile is made and which rules keep the numbers right.

## Why

We build a shared database of brands and models together, so that other users can measure their battery straight away with the right data. Sharing is voluntary. In the monitor, the button **Share profile** shows you what would be shared: only brand, model, the kinds of sensors (the ends of their names) and the numbers you filled in yourself. Nothing personal goes with it, and you send it yourself.

## Reporting a device

Use the form **New device** (Issues → New issue). Fill in what you know and leave the rest empty. Never paste anything personal: no entity ids of your home, names, addresses, IP or MAC addresses, tokens.

## Frozen values

A number that a **factory source** confirms (a data sheet, the warranty terms or the manual of the manufacturer) is **frozen**. In the profile, `frozen` names the field, the **source** (the name of the document and its publisher) and the **date**.

- A frozen value is the truth. Reports of users cannot change it.
- Only a **newer source** of the manufacturer can replace a frozen value, for example a new data sheet or changed warranty terms. The change needs the new source and a newer date, and a line in the **changelog** (`changes`: profile, variant, field and the new source).
- The schema check guards this. The monitor also refuses a new set of profiles that changes a frozen value without a newer source, or that removes or unfreezes one.

## Conflicting reports

When two or more reports for the same brand and type give different values:

1. **The administrator** checks the manufacturer (data sheet, warranty terms, manual).
2. **The factory source wins**, and its source goes into the profile (and the value is frozen).
3. If the administrator finds **no factory source**, the field is **left empty** (the user fills it in when adding the battery), and the report form gets the label **`tegenstrijdig`** (conflicting).

The labels are listed in `.github/labels.yml`. The administrator sets the label; a form cannot do that.

## Changing the files

1. Copy a file of a similar model and change it. Keep to the schema (`schema/`).
2. Add the file to `index.json`, raise `set_version`, and add a line to `changelog.json`.
3. Say for each connection what can be measured (`meetbaar`: `dc`, `alleen_ac`, `geen` or `onbekend`). Use `geen` only when it is certain that nothing can be measured; when you do not know, it is `onbekend`. Fill in a temperature only when the exact key is certain from the source code of the integration; leave it out when in doubt.
4. Run the check of the monitor on the set before you publish it.
