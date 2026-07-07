# Etude de facteurs expliquant la démission d'un salarié  
##Cas de déséquilibre de classe( échantillon en 2 catégories non équilibrées: 84% de prolongations vs 16% de démissions)  
##statistiques descriptives associées aux données RH:  
###volume d'heures supplémentaires, dernière promotion, fréquence des déplacements professionnels, distance domicile-travail, niveau du revenu mensuel, ancienneté,...  
  
##Etude de modèles classiques (Random Forest, Régression Logistique)  
##hyperparametres avec GridSearchCV  
##modèles évalués et optimisés avec SMOTE  
##matrices de confusion (faux/vrais négatifs/positifs), courbes ROC-AUC, Precision-Rappel  
##diagrammes SHAP (Beeswarm, Waterfall)  
  
#technique:  
#Python>=3.9  
#bibliothèques: imblearn,numpy, matplotlib, pandas, scikit-learn, scipy, seaborn, shap