# CHATU data inputs

Data holds the maintained corpus and training inputs used by the bot
repositories. Keep Python bot behavior and generation logic in the
corresponding bot repository.

- `generation/MTS/` contains MOSES generation inputs.
- `generation/sekretariat/` contains AZ corpus inputs used by Sekretariat.
- `rasa-nlu/<service>/` contains the existing versioned Rasa NLU inputs. The
  assembled stack reads the current Sekretariat, AZ and MOSES training
  snapshots from the deployment’s local asset workspace.

[CHATU](https://github.com/CHATU-Berlin/CHATU) assembles these inputs into the
runtime workspace alongside configured assets such as the active database,
RAG index and model archives.
