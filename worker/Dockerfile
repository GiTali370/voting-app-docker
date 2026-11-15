FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src

COPY Worker.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release --no-restore -o /app

FROM mcr.microsoft.com/dotnet/runtime:7.0
WORKDIR /app

RUN adduser --uid 10001 --disabled-password --gecos "" appuser
USER appuser

COPY --from=build /app .

ENTRYPOINT ["dotnet", "Worker.dll"]