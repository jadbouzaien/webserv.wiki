1. Lister tous les serveurs avec une directive listen avec les mêmes IP:PORT
2. Si aucun ne correspond, trouver ceux avec "ANY_IP":PORT
3. Si plusieurs solution: renvoyer, si on le trouve, le premier serveur avec un "server_name" correspondant à HOST. Le cas échéant, renvoyer le premier serveur de la liste