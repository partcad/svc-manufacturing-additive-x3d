# X3D Studios for PartCAD

[X3D Studios](https://x3dstudios.com) as a [PartCAD](https://partcad.org) manufacturer: parts printed in PLA, PETG, ABS,
ASA or TPU and shipped to 25 countries. It needs PartCAD 0.10.165 or later, the first where a provider says what it
prints on.

**Tried against X3D with a test key, and never with a live one**: see [what has been checked, and what has
not](#what-has-been-checked-and-what-has-not) before you order.

```shell
pc qual test -f manufacturability bracket   # would X3D print it?
pc login x3d                                # takes an API key of your account
pc supply quote -p x3d bracket#2 --wait     # X3D's own price, postage included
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
      color: {type: string, default: "x3d:silk-gold"}
```

`x3d` is this package, imported as `x3d` by the package of the part. PartCAD 0.10.168 and before compares the name as it
is written, and needs the full one: `//x3d:silk-gold`, where `x3d` is imported by the package PartCAD runs in.

A plain `red` or `black` is taken as well where X3D has one, though PartCAD counts it as a picture and not a colour that
can be had. A colour is only offered in the materials X3D stocks it in: silk gold is a PLA. Where X3D has no such colour,
`pc supply quote -p x3d` says so and names those it has.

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
* **X3D gives 30 prices an hour** to an account, starting anew on the hour, and prices one model at a time: see below.
* Each different part takes two of those: one to quote it, and one as it is ordered, to hold the order to the total you
  agreed to. An order within the hour of its quote shows you that quote's total, and asks for no price for that.
* X3D takes 120 orders an hour, 30 with a test key. An order of more parts than that needs `pc supply order --wait`, which
  goes on the next hour; without it nothing is ordered. What is ordered by then stands: if you stop it there, order the
  same quote again, which orders nothing twice.

## A quote that is not there yet

`quote` waits for nothing. It answers with what there is and one of four statuses, and PartCAD keeps that in your shop:

| Status       | When                                                                             | What next                       |
| ------------ | -------------------------------------------------------------------------------- | ------------------------------- |
| `completed`  | every part has its price; X3D holds it for a day, and so does PartCAD            | order it                        |
| `pending`    | X3D is still slicing a part, or has given the prices it gives in an hour         | ask again when it says          |
| `connecting` | X3D did not answer                                                               | ask again in half a minute      |
| `failed`     | there is no key, or X3D will not print one of the parts                          | put it right, and ask again     |

Asking again is the same command, or `pc supply quote --request-id <id>`, or "Resume" in the editor's Quotes view. It asks
X3D only for the prices there are not yet. `--wait` does that until the quote is there, which for a cart of more than
30 different parts is past the hour.

PartCAD 0.10.168 and before waits instead, or says why there is no quote.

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

And on 31 December 2026, with the quotes that a shop keeps (PartCAD's pull request 1154):

* a quote of an assembly of three different parts, answered from the shop when it was asked for again, and asked anew with
  `--refresh`;
* a quote of 32 different parts, which is more than X3D prices in an hour: it stopped at 18, said when to go on, and with
  `--wait` went on by itself and was complete 23 seconds after the hour;
* its order, which was three, the same quote again, which made no more, and again once they were cancelled, which was
  refused;
* replacing the key with `pc login --set`, and a wrong one, which was refused and did not take the place of the right one.

**No live key was used**, so paying by card and by a payment link are written from X3D's documentation alone, and
**nothing has been printed**: whether a print comes out as the analysis says is not known. Of the colours, black, silk
gold, desert sand CF, teal green and clear purple were asked for; the others are the ones X3D's documentation listed on 29
December 2026.

Not known, and stated in none of this: which version of its slicer X3D runs, and how it cools what it prints. `h2s`
says nothing of cooling, so an analysis of warpage (`pc cae warpage`) needs the part's own figures.

## Tests

```shell
pip install pytest PyYAML cadquery-ocp-novtk==7.9.3.1.1    # the last for the tests of a model, skipped without it
pytest
```

None of them reaches X3D: they answer for it on this machine.

`printing.py`, `conftest.py` and `test_printing.py` are shared, byte for byte, with
[3DAPI for PartCAD](https://github.com/partcad/svc-manufacturing-additive-3dapi). They are edited in `incubator/_shared_print` of the
[PartCAD repository](https://github.com/partcad/partcad) and copied here by its `copy.sh`, and `printing.sha256` is the
digest the tests hold this copy to.
