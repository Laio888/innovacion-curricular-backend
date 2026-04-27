FROM mcr.microsoft.com/dotnet/runtime:10.0 AS base
USER $APP_UID
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Innovacion Curricular Bakend/Innovacion Curricular Bakend.csproj", "Innovacion Curricular Bakend/"]
RUN dotnet restore "Innovacion Curricular Bakend/Innovacion Curricular Bakend.csproj"
COPY . .
WORKDIR "/src/Innovacion Curricular Bakend"
RUN dotnet build "./Innovacion Curricular Bakend.csproj" -c $BUILD_CONFIGURATION -o /app/build

FROM build AS publish
ARG BUILD_CONFIGURATION=Release
RUN dotnet publish "./Innovacion Curricular Bakend.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Innovacion Curricular Bakend.dll"]
