// Esteira Jenkins (roqueos-ecosystem, docs/planos/2026-12-19-esteira-jenkins.md).
// Gate igual aos jobs de PR do test.yml e do validate-schema.yml (testes com cobertura, docs, manifestos e revisao), juntos no script gate do package.json.
@Library('roqueos') _
roqueosPipeline(stack: 'node', gate: 'yarn install --frozen-lockfile && yarn gate', principal: 'main')
