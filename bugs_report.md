ТҮЗЕТІЛГЕН ҚАТЕЛЕР ЕСЕБІ
Орындаған: Султанова Севинч

ҚАТЕ №1: Файл өлшемі тексерілмейді
Себебі: IFormFile.Length тексерілмеген, 50MB+ файл қабылданып, сервер қатесі шықты.
Debugger: Upload() әрекетінде breakpoint қойып, file.Length = 62MB анықталды.
Шешім: 
if (file.Length > 5 * 1024 * 1024)
    return BadRequest("Файл 5MB-тан аспауы керек");
Нәтиже: Түзетілді ✅

ҚАТЕ №2: Пагинацияда іздеу сүзгісі жоғалады
Себебі: Бет сілтемелерінде search параметрі берілмеген.
Debugger: Watch терезесінде page=2 кезінде search="" болды.
Шешім:
<a asp-action="Index" asp-route-page="@i" asp-route-search="@ViewBag.Search">@i</a>
Нәтиже: Түзетілді ✅
