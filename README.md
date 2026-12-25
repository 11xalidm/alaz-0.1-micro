# Alaz-0.1-Micro

An experimental CPU-first language-model research prototype from Renaex Intelligence.

## Source preview

The public pre-release is [v0.1.2-source-preview](https://github.com/11xalidm/alaz-0.1-micro/releases/tag/v0.1.2-source-preview). Download the [source-only ZIP](https://github.com/11xalidm/alaz-0.1-micro/releases/download/v0.1.2-source-preview/alaz-0.1-micro-source-preview.zip) and its [SHA-256 sidecar](https://github.com/11xalidm/alaz-0.1-micro/releases/download/v0.1.2-source-preview/alaz-0.1-micro-source-preview.zip.sha256). To verify after downloading both files:

```bash
sha256sum -c alaz-0.1-micro-source-preview.zip.sha256
```

The ZIP includes the source code, CPU training and evaluation scripts, configuration, tests, model card, and research reports. It reports full validation results for all six checkpoints across two initialization seeds. The 14 correctness tests passed in the previous release validation. The training corpus, tokenizer model files, and trained checkpoints are excluded.

## Research status

Alaz-0.1-Micro is a 6,516,992-parameter causal next-token model with a hybrid local-convolution and recurrent architecture. It is not a Transformer or a general-purpose assistant. Current next-token loss measurements do not establish useful Azerbaijani generation quality; a short generated sample was repetitive and incoherent. Human quality review remains outstanding.

Source-level permissions for APA Sport and Axar.az material in the existing training corpus remain unresolved. The trained checkpoint and tokenizer are not cleared for redistribution. Apache-2.0 applies only to project source code, not to the data, tokenizer, or weights.
