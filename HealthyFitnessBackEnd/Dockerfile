ROM https://microsoft.com AS build
WORKDIR /src

# Копируем все проекты (Api, Application, Domain, Infrastructure)
COPY . .

# Восстанавливаем зависимости и собираем проект Api
RUN dotnet restore "Api/Api.csproj"
RUN dotnet publish "Api/Api.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM https://microsoft.com AS runtime
WORKDIR /app
COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "Api.dll"]
