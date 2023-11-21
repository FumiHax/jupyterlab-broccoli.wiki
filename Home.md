# JupyterLab-Broccoli
* JupyterLab extension of Blockly
* Fork of [JupyterLab-Blockly](https://github.com/QuantStack/jupyterlab-blockly)

## Applications
* [JupyterLab-Broccoli-Turtle](https://github.com/FumiHax/jupyterlab-broccoli-turtle)
* [JupyterLab-Broccoli-Blocks](https://github.com/FumiHax/jupyterlab-broccoli-blocks)

### github 
* https://github.com/FumiHax/jupyterlab-broccoli
### PyPI
* https://pypi.org/project/jupyterlab-broccoli/
### npm 
* https://www.npmjs.com/package/jupyterlab-broccoli
## Development of Blocks 
* https://github.com/QuantStack/jupyterlab-blockly
* https://github.com/wolfv/jupyterlab-blockly
## Upload
### PIP (PyPI)
<pre>
\rm -r dist
python -m build
twine upload --repository pypi dist/*
</pre>
### NPM
<pre>
jlpm build
cd packages/blockly
npm publish --access public
</pre>

## Trouble Shooting 
### jlpm build 
#### Class 'RenderedCommon' incorrectly implements interface 'IRenderer' 
add ["skipLibCheck": true] to tsconfig.json

#### blocks
<pre>
BlocklyPy.statementToCode(block, 'Do')
BlocklyPy.valueToCode

'check': 'Boolean',
'check': 'Number',
'check': 'String',
'check': 'Array',
'check': ['String', 'Array']
</pre>

* https://developers.google.com/blockly/reference/js/blockly.codegenerator_class.md?hl=ja
* https://developers.google.com/blockly/reference/js/blockly.block_class.md?hl=ja

