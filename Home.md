关于Scratch3.0的数据

Scratch3.0生成的.SB3文件，是一个PK压缩文件，里面应包含：
1. project.json，
2. 图片资源(.png,.jpg,.svg)，或
3. 声音资源(.wav)。

其中，project.json，保存了整个项目的所有数据信息。

targets中保存了背景和角色，以isStage标记。一个项目里，只能有一个舞台。
默认，targets[0]为舞台，角色数据从targets[1]开始。

`{
	"targets": [{
		"isStage": true,
		"name": "Stage",
		"variables": {
			"`jEk@4|i[#Fk?(8x)AV.-my variable": ["我的变量", 0]
		},
		"lists": {},
		"broadcasts": {},
		"blocks": {},
		"comments": {},
		"currentCostume": 0,
		"costumes": [{
			"assetId": "cd21514d0531fdffb22204e0ec5ed84a",
			"name": "背景1",
			"md5ext": "cd21514d0531fdffb22204e0ec5ed84a.svg",
			"dataFormat": "svg",
			"rotationCenterX": 240,
			"rotationCenterY": 180
		}],
		"sounds": [{
			"assetId": "83a9787d4cb6f3b7632b4ddfebf74367",
			"name": "啵",
			"dataFormat": "wav",
			"format": "",
			"rate": 48000,
			"sampleCount": 1123,
			"md5ext": "83a9787d4cb6f3b7632b4ddfebf74367.wav"
		}],
		"volume": 100,
		"layerOrder": 0,
		"tempo": 60,
		"videoTransparency": 50,
		"videoState": "on",
		"textToSpeechLanguage": null
	}, {
		"isStage": false,
		"name": "Car",
		"variables": {},
		"lists": {},
		"broadcasts": {},
		"blocks": {
			"L}D^uAGVIT6bC7mWXMqE": {
				"opcode": "motion_movesteps",
				"next": "Yx/Rki=g,n~OWn6BcOZb",
				"parent": null,
				"inputs": {
					"STEPS": [1, [4, "10"]]
				},
				"fields": {},
				"shadow": false,
				"topLevel": true,
				"x": 90,
				"y": 117
			},
			"Yx/Rki=g,n~OWn6BcOZb": {
				"opcode": "motion_ifonedgebounce",
				"next": null,
				"parent": "L}D^uAGVIT6bC7mWXMqE",
				"inputs": {},
				"fields": {},
				"shadow": false,
				"topLevel": false
			}
		},
		"comments": {},
		"currentCostume": 0,
		"costumes": [{
			"assetId": "bcf454acf82e4504149f7ffe07081dbc",
			"name": "造型1",
			"bitmapResolution": 1,
			"md5ext": "bcf454acf82e4504149f7ffe07081dbc.svg",
			"dataFormat": "svg",
			"rotationCenterX": 48,
			"rotationCenterY": 50
		}, {
			"assetId": "0fb9be3e8397c983338cb71dc84d0b25",
			"name": "造型2",
			"bitmapResolution": 1,
			"md5ext": "0fb9be3e8397c983338cb71dc84d0b25.svg",
			"dataFormat": "svg",
			"rotationCenterX": 46,
			"rotationCenterY": 53
		}],
		"sounds": [],
		"volume": 100,
		"layerOrder": 1,
		"visible": true,
		"x": 0,
		"y": 0,
		"size": 100,
		"direction": 90,
		"draggable": false,
		"rotationStyle": "all around"
	}],
	"monitors": [],
	"extensions": [],
	"meta": {
		"semver": "3.0.0",
		"vm": "0.2.0-prerelease.20210120142104",
		"agent": "Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.69 Safari/537.36"
	}
}`
