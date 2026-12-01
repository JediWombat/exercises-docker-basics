FROM ubuntu:24.04

WORKDIR /

#RUN touch additional.txt

RUN apt update
RUN apt install -y curl

COPY script.sh .

CMD ["./script.sh"]
