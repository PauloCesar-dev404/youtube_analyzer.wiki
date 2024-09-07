
# YouTube Analyzer

A biblioteca `YouTube Analyzer` facilita a extração e análise de metadados de vídeos públicos no YouTube, além de permitir o download de vídeos e legendas, análise de playlists e filtragem de URIs de vídeo.

>[!Warning]
> Atenção com as Ações realizadas com uso desta lib,não compartilhe vídeos/áudios baixados sem a devida autorização do propietário.... 
## Principais Funcionalidades

- [Obtenção de Metadados de Vídeos](#obter-detalhes-de-um-vídeo)
- [Análise de Playlists](#analisar-playlists)
- [Obter URIs de um vídeo](#obter-detalhes-de-uris-de-vídeos)
- [Obter URIS de faixas de audio](#obter-detalhes-de-uris-de-áudio)
- [Baixar vídeo](#download-de-vídeos)
- [Baixar faixa de audio](#download-de-faixa-de-audios)
- [Baixar melhor resolução disponível](#donwload-de-um-vídeo-com-a-melhor-resolução)

## Exemplos de Uso

### Obter Detalhes de um Vídeo

```python
from youtube_analyzer import VideoMetadates, Captions

# Crie uma instância da classe VideoMetadates
yt = VideoMetadates()

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = ''
video = yt.get_video_info(url_video=url_video)

# Imprima as informações do vídeo
print("Título do vídeo:", video.title)
print("Descrição do vídeo:", video.description)
print("Thumbnails do vídeo:", video.thumbnails)
print("Autor do vídeo:", video.author)
print("Número de visualizações:", video.viewCount)
print("É privado:", video.is_private)
print("É um vídeo ao vivo:", video.isLiveContent)
```

### Obter Legendas

```python
import os
from youtube_analyzer import Captions

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = ''
lg = Captions(url_video=url_video)

# Diretório onde as legendas serão salvas
out = 'captions_dir'
os.makedirs(out, exist_ok=True)

# Obter legendas disponíveis no vídeo
captions = lg.captions_in_video
captions_disponiveis = captions.get_languages()  # Lista de idiomas disponíveis
print("Legendas disponíveis:", captions_disponiveis)

# Baixar legendas em português
# Substitua 'pt' pelo código de idioma desejado se necessário
captions.download_subtitles(language_code='pt', logs=True, out_dir=out)
```

### Analisar Playlists
>[!Note]
>Não tem suporte para playlists privadas

>[!IMPORTANT]
> dependendo da quantidade de vídeos contidos na playlist o processo é um pouco demorado....

```python
from youtube_analyzer import PlaylistMetadates

# Substitua 'url-playlist' pelo URL da playlist que você deseja analisar
url_playlist = ''
pl = PlaylistMetadates()

# Obter informações da playlist
playlist = pl.get_playlist_info(playlist_url=url_playlist)

# Exibir informações da playlist
print("Privada:", playlist.is_private)  # Verificar se a playlist é privada
print("Quantidade de vídeos:", playlist.count)  # Quantidade de vídeos na playlist
print("Título da playlist:", playlist.playlist_name)  # Título da playlist
print("Imagem da playlist:", playlist.image)  # Imagem da playlist
print("Descrição da playlist:", playlist.description)  # Descrição da playlist

if not playlist.is_private:
    # Obter e exibir todos os vídeos da playlist
    videos = playlist.get_all_videos  # Lista de dicionários contendo informações dos vídeos
    for video in videos:
        print("Título do vídeo:", video.get('title'))
        print("URL do vídeo:", video.get('url'))
        print("Descrição do vídeo:", video.get('description'))
        print("Duração do vídeo:", video.get('duration'))
        print()  # Linha em branco para separar vídeos
```

### Obter Detalhes de URIs de Vídeos

```python
from youtube_analyzer import VideoMetadates

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = ''
yt = VideoMetadates()

# Obtém as informações do vídeo
v = yt.get_video_info(url_video=url_video)

# Obtém todas as resoluções disponíveis para o vídeo com a propriedade get_resolutions
uris = v.uris_stream.get_resolutions
print("Resoluções disponíveis:")
print(uris)

# Define o filtro para a resolução e tipo de URI desejados
resolution_filter = '1280x720'
typeuri = 'video/mp4'

# Filtra e obtém os dados da resolução desejada
uri_filter = v.uris_stream.filter_resolution(resolution_filter=resolution_filter, typeuri=typeuri)

# Exibe as informações do URI filtrado
print("URL temporária de download:", uri_filter.url)
print("Qualidade:", uri_filter.quality)
print("FPS:", uri_filter.fps)
print("iTag:", uri_filter.itag)
print("Largura:", uri_filter.width)
print("Altura:", uri_filter.height)
print("Bitrate:", uri_filter.bitrate)
print("Rótulo de qualidade:", uri_filter.qualityLabel)
print("Tipo de projeção:", uri_filter.projectionType)
print("Faixa de inicialização:", uri_filter.initRange)
print("Duração aproximada (ms):", uri_filter.approxDurationMs)
print("Última modificação:", uri_filter.lastModified)
print("MimeType:", uri_filter.mimeType)
print("Bitrate médio:", uri_filter.averageBitrate)
print("Faixa de índice:", uri_filter.indexRange)
```
### Obter Detalhes de URIs de Áudio

```python

from youtube_analyzer import VideoMetadates

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = ''
yt = VideoMetadates()

# Obtém as informações do vídeo
v = yt.get_video_info(url_video=url_video)

# Obtém todas as qualidades de áudio disponíveis para o vídeo com a propriedade get_all_audios_quality
audio_uris = v.uris_stream.get_all_audios_quality
print("Qualidades de áudio disponíveis:")
print(audio_uris)

# Define o filtro para a qualidade e tipo de URI de áudio desejados
audio_quality_filter = 'AUDIO_QUALITY_MEDIUM'
typeuri = 'audio/mp4'

# Filtra e obtém os dados da qualidade de áudio desejada
audio_filter = v.uris_stream.filter_audio_quality(audio_quality='',type_audio='')

# Exibe as informações do URI de áudio filtrado
print("URL temporária de download:", audio_filter.url)
print("Qualidade:", audio_filter.quality)
print("Taxa de bits:", audio_filter.bitrate)
print("Tipo MIME:", audio_filter.mimeType)
print("Faixa de inicialização:", audio_filter.initRange)
print("Duração aproximada (ms):", audio_filter.approxDurationMs)
print("Última modificação:", audio_filter.lastModified)
print("Faixa de índice:", audio_filter.indexRange)
print("Taxa de amostragem:", audio_filter.audioSampleRate)
print("Número de canais:", audio_filter.audioChannels)
print("Intensidade (dB):", audio_filter.loudnessDb)



```
### Download de Vídeos

```python
import os
from youtube_analyzer import VideoMetadates

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = 'URL_DO_VÍDEO_AQUI'
yt = VideoMetadates()

# Obtém as informações do vídeo
v = yt.get_video_info(url_video=url_video)

# Obtém todas as resoluções disponíveis para o vídeo
uris = v.uris_stream.get_resolutions
print("Resoluções disponíveis:")
print(uris)

# Define o filtro para a resolução e tipo de URI desejados
resolution_filter = '1280x720'
typeuri = 'video/mp4'

# Filtra e obtém os dados da resolução desejada
uri_filter = v.uris_stream.filter_resolution(resolution_filter=resolution_filter, typeuri=typeuri)
if uri_filter:
    out = 'Videos'
    os.makedirs(out, exist_ok=True)
    title = v.title
    uri = uri_filter.url
    # Baixa o vídeo
    uri_filter.download_video(title=title, output_dir=out, overwrite_output=True, logs=True)
else:
    print("Nenhuma resolução correspondente encontrada.")
```
### Download de faixa de audios

```python
import os
from youtube_analyzer import VideoMetadates

# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = 'url-video'
yt = VideoMetadates()

# Obtém as informações do vídeo
v = yt.get_video_info(url_video=url_video)

# Obtém todas as resoluções disponíveis para o vídeo
uris = v.uris_stream.get_all_audios_quality
print("Resoluções disponíveis:")
print(uris)

# Define o filtro para a resolução e tipo de URI desejados
audioQuality = 'AUDIO_QUALITY_LOW'
typeAudio = 'audio/mp4'

# Filtra e obtém os dados da resolução desejada
uri_filter = v.uris_stream.filter_audio_quality(audio_quality=audioQuality, type_audio=typeAudio)
if uri_filter:
    out = 'Audio'
    os.makedirs(out, exist_ok=True)
    title = v.title
    uri = uri_filter.url
    # Baixa o áudio
    uri_filter.download_audio(title=title,output_dir=out, overwrite_output=True, logs=True)
else:
    print("Nenhuma resolução correspondente encontrada.")

```
### Donwload de um vídeo com a melhor resolução
>[!TIP]
>Estou usando a lib [ffmpeg-for-python](https://pypi.org/project/ffmpeg-for-python/) para remuxar ambos

```python
import os
from youtube_analyzer import VideoMetadates
from ffmpeg_for_python import FFmpeg
# Substitua 'url-video' pelo URL do vídeo que você deseja analisar
url_video = 'url-video'
yt = VideoMetadates()
# Obtém as informações do vídeo
v = yt.get_video_info(url_video=url_video)
# Obtém a melhor resolução disponível para o vídeo
# Define o filtro para a resolução e tipo de URI desejados
resolution_filter = v.uris_stream.get_highest_resolution.get('resolution')
type_uri = v.uris_stream.get_highest_resolution.get('typeUri')

# Filtra e obtém os dados da resolução desejada, e audios
uri_filter = v.uris_stream.filter_resolution(resolution_filter=resolution_filter, typeuri=type_uri)

typeAudio = v.uris_stream.get_best_audio_quality.get('typeAudio')
audioQuality = v.uris_stream.get_best_audio_quality.get('audioQuality')

audio_filter = v.uris_stream.filter_audio_quality(type_audio=typeAudio,audio_quality=audioQuality)

# dir de saída
out = 'Videos'
os.makedirs(out, exist_ok=True)
### titulo do video e url
title = v.title
uri = uri_filter.url

# Baixa o vídeo
video_path = uri_filter.download_video(title=title,output_dir=out, overwrite_output=True, logs=True)
    
# baixar audio...
audio_path = audio_filter.download_audio(title=f'AUDIO_{title}',output_dir=out,overwrite_output=True,logs=True)

####  usando ffmpeg para remuxar

ffmpeg = FFmpeg()
ffmpeg.overwrite_output.input(video_path).input(audio_path).copy_codecs.run(capture_output=True)


```




>[!CAUTION] 
> observações qualidades a partir de 720p tem audio e video separados...então é necessário ter um método para remuxar ambos,use a lib [ffmpeg-for-python](https://pypi.org/project/ffmpeg-for-python/) um Wrapper para o binário FFmpeg.

## Contribuição

Se você deseja contribuir para o desenvolvimento da biblioteca, sinta-se à vontade para enviar pull requests ou abrir issues 

## Licença

A biblioteca `YouTube Analyzer` está licenciada sob a MIT License.

