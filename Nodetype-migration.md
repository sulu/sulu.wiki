## Migration command

Path (routes):

````
./app/console doctrine:phpcr:node:update --query "SELECT * FROM [nt:unstructured] WHERE [jcr:mixinTypes] = 'sulu:path'" --apply-closure "\$originalPath = \$node->getPath(); echo basename(\$originalPath); if (basename(\$originalPath) == '') { return; }; \$session->move(\$node->getPath(), \$node->getPath() . '-old'); \$session->save(); \$session->refresh(false); \$parent = \$session->getNode(dirname(\$originalPath)); \$newNode = \$parent->addNode(basename(\$originalPath), 'sulu:structureroute1'); \$session->save(); foreach (\$node->getNodes() as \$name => \$child) { \$session->move(\$child->getPath(), \$newNode->getPath() . '/' . \$name); }; foreach (\$node->getReferences() as \$refProp) { \$refProp->setValue(\$newNode->getIdentifier()); }; \$node->setProperty('fuck', 'fuck'); \$session->save();"
````

Content:

````
./app/console doctrine:phpcr:node:update --query "SELECT * FROM [nt:unstructured] WHERE [jcr:mixinTypes] = 'sulu:content'" --apply-closure "\$originalPath = \$node->getPath(); echo basename(\$originalPath); if (basename(\$originalPath) == '') { return; }; \$session->move(\$node->getPath(), \$node->getPath() . '-old'); \$session->save(); \$session->refresh(false); \$parent = \$session->getNode(dirname(\$originalPath)); \$newNode = \$parent->addNode(basename(\$originalPath), 'sulu:structurecontent1'); \$session->save(); foreach (\$node->getNodes() as \$name => \$child) { \$session->move(\$child->getPath(), \$newNode->getPath() . '/' . \$name); }; foreach (\$node->getReferences() as \$refProp) { \$refProp->setValue(\$newNode->getIdentifier()); }; \$node->setProperty('__fuckcontent', 'fuck'); \$session->save();"
````

