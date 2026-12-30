# X3D Studios for PartCAD

[X3D Studios](https://x3dstudios.com) as a [PartCAD](https://partcad.org) manufacturer: parts printed in PLA, PETG, ABS,
ASA or TPU and shipped to 25 countries. It needs PartCAD 0.10.165 or later, the first where a provider says what it
prints on.

**Tried against X3D with a test key, and never with a live one**: see [what has been checked, and what has
not](#what-has-been-checked-and-what-has-not) before you order.

```shell
pc qual test -f manufacturability bracket   # would X3D print it?
pc login x3d                                # takes an API key of your account
pc supply quote -p x3d bracket#2            # X3D's own price, postage included
pc supply order -p x3d <the quote's id>     # shows the total, and asks
```

Import it under any name, and name it as a supplier of what you have printed:

```yaml
dependencies:
  x3d:
    type: git
    url: https://github.com/partcad/svc-manufacturing-additive-x3d
suppliers:
  x3d:x3d:
```

## What is printed is X3D's slice, not PartCAD's

X3D takes a model and slices it itself: it has no way to be sent G-code or a slicer's project. PartCAD is told so
(`takes: model`), and plans and analyses the part on `h2s`, the printer declared here, whose settings are the ones
OrcaSlicer publishes for the printer and the profile X3D says it slices with. That makes the analysis one of a print
*like* the one you get, not of the same program.

| Of the part's `fff:` settings | X3D                                                                         |
| ----------------------------- | --------------------------------------------------------------------------- |
| `layerHeight`, `nozzle`       | follows them                                                                |
| `infill`                      | follows it, from 10% to 100%                                                |
| `toolAxis`                    | the model is sent the way up it was analysed, with a note asking to keep it |
| `walls`, `topLayers`, `bottomLayers`, `infillPattern` | cannot be told: `pc qual test` warns where a part has other ones than X3D's profile |

X3D moves what it does not take to the nearest it does, and says what it applied: `quote` refuses to go on when that is
not what it sent.

## Colours

The package declares every colour X3D stocks, under the name X3D sells it by, and a part names one:

```yaml
parts:
  knob:
    parameters:
      color: {type: string, default: "//x3d:silk-gold"}
```

The colour is given by its full name: `//x3d` is this package, imported as `x3d` by the package PartCAD runs in. A part
that is not the print of another (`source:`) and says `x3d:silk-gold` instead is compared as it is written, matches nothing,
and is quoted by nobody, without a word.

A plain `red` or `black` is taken as well where X3D has one, though PartCAD counts it as a picture and not a colour that
can be had. A colour is only offered in the materials X3D stocks it in: silk gold is a PLA.

## Ordering

* **An order is of one model.** A cart of several parts is several orders, each with its own postage. The quote says so.
* **A new live key only makes payment links.** The order is then placed and not paid for, X3D prints nothing until it
  is, and PartCAD shows where to pay. Turn card payments on for the key on X3D's page to have it charge your card.
* **A test key (`x3d_test_...`) prints nothing and charges nothing**, and is the way to try all of this.
* `order` asks for each price again first and orders nothing above the total you agreed to. If X3D takes an order for
  more than it had just quoted, or one part of several fails, what was ordered is cancelled, and the message says how
  that went for each.
* Ordering the same quote twice is one order: each is asked for under a name made of the quote. So an order that was
  cancelled needs a new quote.
* **X3D gives 30 prices an hour** to an account, starting anew on the hour, and prices one model at a time. A cart that
  needs more takes until the next hour: `pc supply quote` says how far it is and when it goes on, waits, and asks for
  the rest alone. Ctrl-C stops it, and `--no-wait` fails instead of waiting. The editor's Buy tab fills in the same way.
* Each different part takes two of those: one to quote it, and one as it is ordered, to hold the order to the total you
  agreed to. An order within the hour of its quote shows you that quote's total, and asks for no price for that.
* X3D takes 120 orders an hour, 30 with a test key. An order of more parts than that waits in the same way, and what is
  ordered by then stands: if you stop it there, order the same quote again, which orders nothing twice.
* A PartCAD that cannot wait yet is told why there is no quote, and when X3D gives prices again.

## Parameters

| Parameter         | Default    | Meaning                                                                   |
| ----------------- | ---------- | ------------------------------------------------------------------------- |
| `apiKey`          |            | What `pc login` keeps                                                     |
| `defaultColor`    | `Black`    | For a part that says no `color:`                                          |
| `shippingSpeed`   | `standard` | `express` and `overnight` are within the United States only               |
| `supportRemoval`  | `false`    | Have X3D take the supports off, for a fee                                 |
| `apiUrl`          |            | X3D's address, for a test against another                                 |

The address and the phone number come from the `user:` section of PartCAD's configuration. Without a country there, a
quote is for the United States and says so.

## What has been checked, and what has not

Run against X3D itself on 30 December 2026, with a test key and PartCAD 0.10.166:

* logging in, with that key and with a wrong one;
* prices, of `bracket` and of a part in each of the other four materials, with layers of 0.12 and 0.2 mm and an infill of
  15% to 40%: X3D said it would print each at just that;
* orders: of one part, of two parts as two orders, and of one quote twice, which made one order;
* cancelling them, after which the same quote is refused rather than taken for ordered.

**No live key was used**, so paying by card and by a payment link are written from X3D's documentation alone, and
**nothing has been printed**: whether a print comes out as the analysis says is not known. Of the colours, black, silk
gold, desert sand CF, teal green and clear purple were asked for; the others are the ones X3D's documentation listed on 29
December 2026.

Not known, and stated in none of this: which version of its slicer X3D runs, and how it cools what it prints. `h2s`
says nothing of cooling, so an analysis of warpage (`pc cae warpage`) needs the part's own figures.

## Tests

```shell
pip install pytest PyYAML cadquery-ocp-novtk    # the last for the tests of a model, skipped without it
pytest
```

None of them reaches X3D: they answer for it on this machine.

`printing.py`, `conftest.py` and `test_printing.py` are shared, byte for byte, with
[3DAPI for PartCAD](https://github.com/partcad/svc-manufacturing-additive-3dapi). They are edited in `incubator/_shared_print` of the
[PartCAD repository](https://github.com/partcad/partcad) and copied here by its `copy.sh`, and `printing.sha256` is the
digest the tests hold this copy to.
