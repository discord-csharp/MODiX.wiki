Modix uses Kubernetes to orchestrate its various components and services. You can view the cluster configuration [here](https://github.com/discord-csharp/MODiX/blob/master/modix-kubernetes.yml) - each section has a comment header to help you read through it. 

# What's a Kubernetes?
Kubernetes is used to compose & orchestrate containers - typically created with Docker. Modix itself is one container, part of the greater cluster along with a database service, CSDiscord, etc.

# What does the Modix pipeline work?
We utilize [Azure Pipelines](https://azure.microsoft.com/en-us/services/devops/pipelines/) for Modix's deployment. It builds the Modix container, uploads it to the Docker hub, and triggers a deployment on our Kubernetes cluster to update any relevant containers. This allows us to have a very simple deployment workflow, where all it takes is a commit on Master to push changes into production right away - for better, [or](https://github.com/discord-csharp/MODiX/commit/b3dd4f2fa1e0e73fe7097b4947904cdce41ba728) [for](https://github.com/discord-csharp/MODiX/commit/dd6fb7c2a4ae1956a23f032825aa0262e586582e) [worse](https://github.com/discord-csharp/MODiX/commit/6489654dd0f02fdd474b6c10ac5da5a54dc0515b).

# What's a container?
Great question, but, [outside the scope of this documentation](https://www.docker.com/resources/what-container) - regardless, here's a quick rundown of Modix's `Dockerfile`: 

>Basing off the .NET Core 2.1 SDK image, build & publish Modix.sln for the Linux 64-bit target
```
FROM microsoft/dotnet:2.1-sdk as dotnet-build
WORKDIR /src
COPY . .
RUN dotnet publish Modix.sln -r linux-x64 -f netcoreapp2.1 -o /app
```

>Now, basing off the NodeJS 9.0 image, restore packages for & build the frontend
```
FROM node:9 as node-build
WORKDIR /src
COPY Modix.Frontend .
RUN npm install && npm run build
```

>Finally, from the ASP.NET Core runtime image, copy the built application and the built frontend from the previous temporary containers into the appropriate locations in the final container
```
FROM microsoft/dotnet:2.1-aspnetcore-runtime
WORKDIR /app
COPY --from=dotnet-build /app .
COPY --from=node-build /src/dist ./wwwroot
ENTRYPOINT ["dotnet", "Modix.dll"]
```