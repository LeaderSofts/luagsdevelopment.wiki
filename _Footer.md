local static function calcular(a,b,op)

	local tipoOperacao
	local resultado

	if op == '+' then
		tipoOperacao = "adição"
	else if op == "-" then
		tipoOperacao = "subtração"
	else if op == "x" then
		tipoOperacao = "multiplicação"
	else if op == "*" then
		tipoOperacao = "multiplicação"
	else if op == "/" then
		tipoOperacao = "divisão"
	else
		print("Operação inválida! Utilize '+','-','*' ou '/' ")
	end

        if op == '+' then resultado = a+b
	else if op == "-" then	then resultado = a-b
	else if op == "x" then	then resultado = a*b
	else if op == "*" then	then resultado = a*b
	else if op == "/" then	then resultado = a/b
	else
		print("Operação inválida! Utilize '+','-','*' ou '/' ")
	end

	print ("O resultado da " .. tipoOperacao .. 'é' .. resultado ..!)

end

function main()

  

end

main()