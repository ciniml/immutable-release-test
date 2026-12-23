# immutable-release-test

GitHub の Immutable Releases と Artifact Attestations の動作確認用リポジトリです。実用のソフトウェアではありません。

```bash
gh release verify-asset TAG FILE -R ciniml/immutable-release-test
gh attestation verify FILE -R ciniml/immutable-release-test \
  --signer-workflow ciniml/immutable-release-test/.github/workflows/release.yml
```
