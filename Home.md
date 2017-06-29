Welcome to the khinsert wiki!
### # 



`			for (int i = 0; i < list.size(); i++) {`
						`map = (Map<String,Object>)list.get(i);`
						`compileStatus = createIniFile(map);`
						`if(!compileStatus){`
							`map.put("malMakeStatus", "F");`
							`STService.updateMalMakeStatus(map);	`
						`}`
					`}`
