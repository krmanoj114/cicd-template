FROM tcr.ap.toyota-asia.com/golden-image/ubi8/nodejs-14:latest

ADD /src .
RUN npm install

ENV TZ=James

EXPOSE 8080
CMD ["npm", "start"]