# Model

Model is used by a note type.  
It specifies how the data is transformed into cards.

- Model
  - modelName(String): the name of the module.
  - css(String): the display style of the note type.
  - modelId(String): required by Genanki, generating by modelName(hash).
  - fields(List): Front Field, Back Field,and things like that.
  - templates(List)
  - isCloze(Int): 0 for non-cloze and 1 for cloze.
