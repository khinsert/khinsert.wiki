Welcome to the khinsert wiki!
### # 



```
					//3. 악성코드 동작옵션 ini 파일 생성하기
					for (int i = 0; i < list.size(); i++) {
						map = (Map<String,Object>)list.get(i);
						compileStatus = createIniFile(map);
						if(!compileStatus){
							map.put("malMakeStatus", "F");
							STService.updateMalMakeStatus(map);	
						}
					}

```
