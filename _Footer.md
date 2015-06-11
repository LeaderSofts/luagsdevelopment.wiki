FOR i = 1 TO jnMaxLine

	CREATE CURSOR Xloc ( line1 character(254) , line2 character(254) )
	INSERT INTO Xloc (line1,line2) VALUES ( jaJSon[i],jaJSon[i+1] )
	CREATE CURSOR Xgeral(info character(254) )
	*c = STR(jaJSon[i])
	c = jaJSon[i]
	MESSAGEBOX(c)
	INSERT INTO Xgeral(info) VALUES (c)

	SELECT * FROM Xgeral INTO CURSOR Xloc2 WHERE Xgeral = ' "start_address" : %'
	BROWSE
	SELECT * FROM Xloc INTO CURSOR Xloc2 WHERE Xloc.table = "%"start_address" : %"
	jaJTempLine = ALINES(jsLsd,loc2) && Percorrer cada linha da tabela
	if('"end_adress" :  "' = jaJTempLine )then
		if(jaJTempLine == lcTempOrigem)then
			MESSAGEBOX("Origem: " + jsLsd[i] )
			CREATE TABLE leandro ( linhaInfo varchar(254) NOT NULL, linhaInfo1 character(254) NOT NULL)
			INSERT INTO leandro(linhaInfo) VALUES (jsLsd[i],jsLsd[i+1] )
		ELSE
			MESSAGEBOX("Não foi possível criar a tabela")
		ENDIF
	endif

	
	lsd = STREXTRACT(jaJSon[i],'"duration" : {;
                  "text" : ",')
	IF ( LEN(lsd) = 0 ) THEN
		MESSAGEBOX("Valor não encontrado!")
	ENDIF


	
ENDFOR