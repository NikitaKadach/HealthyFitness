ARG REGISTRY
FROM ${REGISTRY}/dotnet/sdk:10.0 AS build
WORKDIR /src

COPY . .

RUN PROJECT_PATH=$(find . -name "Api.csproj" | head -n 1) && \
    dotnet restore "$PROJECT_PATH" && \
    dotnet publish "$PROJECT_PATH" -c Release -o /app/publish /p:UseAppHost=false

FROM ${REGISTRY}/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .

ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

ENTRYPOINT ["dotnet", "Api.dll"]
