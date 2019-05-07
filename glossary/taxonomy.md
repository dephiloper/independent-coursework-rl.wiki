# Taxonomy

## model-free or model-based
Der Begriff **model-free** bedeutet, dass sich die Methode keine Vorstellung des Environments oder des Rewards macht.
Die Einschätzung der Welt erfolgt uninterpretiert durch die Observations. Es werden keine Vermutungen über die Funktionsweise des Environments gemacht.

Methoden, die **model-based** sind, versuchen Vermutungen über Environment und Rewards zu machen und basierend auf diesen Vermutungen Actions zu wählen.
Environments und Rewards können mehrere Schritte in die Zukunft betrachtet werden.

## value-based or policy-based
**value-based** Methoden vergleichen mögliche Actions und wählen die Action mit der besten Bewertung.

Bei **policy-based** Methoden wird, auf Grundlage der Observation, eine Action gewählt, ohne dabei unterschiedliche Actions zu vergleichen.

## on-policy or off-policy
Bei Methoden die **on-policy** sind, verändern sich die Trainingsdaten abhängig vom eigenen Verhalten.

Bei **off-policy** Methoden können auch alte Trainingsdaten verwendet werden, da die Wahl der Actions des Agenten nicht in die Auswahl der Trainingsdaten einfließt.
