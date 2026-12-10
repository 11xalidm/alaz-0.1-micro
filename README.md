# Alaz-0.1-Micro

An experimental CPU-first language-model research prototype from Renaex Intelligence.

## Source preview

Download the [source-only preview ZIP](./alaz-0.1-micro-source-preview.zip) and [SHA-256 sidecar](./alaz-0.1-micro-source-preview.zip.sha256). Check the archive with:

```bash
sha256sum -c alaz-0.1-micro-source-preview.zip.sha256
```

The archive contains the model implementation, CPU training and evaluation scripts, tests, configuration, and research reports. It excludes the training corpus, tokenizer model files, and trained checkpoints.

## Research status

Alaz-0.1-Micro is a 6.52-million-parameter causal next-token model with a hybrid local-convolution and recurrent architecture. It is not a Transformer and is not a general-purpose assistant. Current next-token loss measurements do not establish useful Azerbaijani generation quality; a short generated sample was repetitive and incoherent.

The selected checkpoint was trained on a corpus whose source-level permissions remain unresolved. The checkpoint and tokenizer are therefore not included or cleared for redistribution. See the model card and data-source rights audit inside the archive for methodology, results, and limitations.

The source code is licensed under Apache-2.0. That license does not apply to the training data, tokenizer, or model weights.
