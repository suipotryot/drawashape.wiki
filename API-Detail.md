# Contenu de l'API
## Action sur l'API
### Création de la Scene et des DrawZones
* **new DrawZone.Scene()** Retourne une Scene contenant un shape correspondant à l'échelle.

### Actions sur la Scene
* OK **Scene.draw2Din($el: DOM)** Affiche la DrawZone2D de la Scene dans l'élément $el donné. 
* OK **Scene.draw3Din($el: DOM)** Affiche la DrawZone3D de la Scene dans l'élément $el donné.
* OK **Scene.setColor(color: str, colororig=false : str) : void** -> Détermine la couleur des shapes futurs. Si colororig est passée en paramètre, change la couleur de tous les tracés de la couleur colororig vers la couleur color.
* OK **Scene.setDrawTyep(type: str) : void** -> Détermine le type des shapes futurs ("rect", "line")
* **Scene.getSelection() : Shape[]** -> Retourne un tableau contenant tous les tracés sélectionnés dans la zone.
* OK **Scene.setDimension({stroke: float, height: float, up: float}, color=false : str) : void** -> Détermine l'épaisseur/la hauteur/la distance au sol des tracés futurs. Si une couleur est passée en paramètre, redimensionne en plus toutes les épaisseurs/hauteurs/distances au sol des traits de la couleur donnée.
* **Scene.setScale(val: float) : void** -> Détermine la valeur de l'échalle associée au shape d'échelle.
* OK **Scene.selectAll(color=false : str) : void** -> Sélectionne tous les shapes de la Scene (mais pas l'échelle). Si une couleur est donnée, sélectionne uniquement les shapes de la couleur.
* OK **Scene.deleteSelection() : int** -> Supprime les shapes selectionnés, retourne le nombre de shapes supprimés de la sorte.
* **Scene.toJSON() : json** -> Retourne l'export JSON de la Scene.
* **Scene.loadJSON(json:json) : void** -> Charge et trace les shapes du json passé en paramètre.

### Evenements de la Scene
* **shapedrawed** -> lancé lorsqu'un shape a été tracé. **event.shape** contient le shape en question.
* **shapeupdated** -> lancé lorsqu'un shape a été redimensionné. **event.shape** contient le shape en question.