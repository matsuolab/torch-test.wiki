## 候補
[VAE](https://github.com/y0ast/VAE-Torch/blob/master/continuousva.lua)
* GPUが動かない
* 動かせたところで面白いDemoかどうかはわからない

Error箇所（バックプロパゲーションしてるところ）

```
x, batchlowerbound = optim.adagrad(opfunc, parameters, config, state)
```

Error Message
```
/home/ubuntu/torch/install/bin/luajit: /home/ubuntu/torch/install/share/lua/5.1/nn/Linear.lua:52: expected arguments: *CudaTensor~2D* [CudaTensor~2D] [float] CudaTensor~1D CudaTensor~1D | *CudaTensor~2D* float [CudaTensor~2D] float CudaTensor~1D CudaTensor~1D
stack traceback:
	[C]: in function 'addr'
	/home/ubuntu/torch/install/share/lua/5.1/nn/Linear.lua:52: in function 'updateOutput'
	/home/ubuntu/torch/install/share/lua/5.1/nn/Sequential.lua:25: in function 'updateOutput'
	/home/ubuntu/torch/install/share/lua/5.1/nn/Sequential.lua:25: in function 'forward'
	binaryva.lua:103: in function 'opfunc'
	/home/ubuntu/torch/install/share/lua/5.1/optim/adagrad.lua:30: in function 'adagrad'
	binaryva.lua:119: in main chunk
	[C]: in function 'dofile'
	...untu/torch/install/lib/luarocks/rocks/trepl/scm-1/bin/th:131: in main chunk
	[C]: at 0x00406640
```

[Face Detector](https://github.com/y0ast/VAE-Torch/blob/master/continuousva.lua)
* 未検証

[nngraph](https://github.com/torch/nngraph)
* nnで作ったmlpを視覚化
* Torchの特徴（拡張性が高い）というのが現れていていいかもしれない。